# eMMC 固件 Latency Control 设计方案报告

> 本文档整理自 2026-08-04 ~ 2026-08-05 的多轮设计讨论，内容覆盖：系统参数确认、资源与时序账、两级控制环、缓冲借用协议、Mapping Build 随机度问题的根因与解决路线、GC 调度、推荐参数表以及验证实验。

---

## 目录

1. [目标](#1-目标)
2. [系统已知条件（原始输入）](#2-系统已知条件原始输入)
3. [会话中确认与补充的参数](#3-会话中确认与补充的参数)
4. [资源账](#4-资源账)
5. [时序与带宽账](#5-时序与带宽账)
6. [硬约束](#6-硬约束)
7. [总体架构：两级控制环与优先级](#7-总体架构两级控制环与优先级)
8. [缓冲借用协议](#8-缓冲借用协议)
9. [Host Write 路径](#9-host-write-路径)
10. [Mapping Build 设计](#10-mapping-build-设计)
11. [GC 调度设计](#11-gc-调度设计)
12. [推荐参数汇总](#12-推荐参数汇总)
13. [验证实验](#13-验证实验)
14. [待确认事项](#14-待确认事项)
15. [会话演进与决策记录](#15-会话演进与决策记录)
16. [结论](#16-结论)

---

## 1. 目标

在 eMMC 固件中实现 Latency Control，需同时满足三个目标：

1. **Host Write 速度尽量快**：持续写吞吐不因固件内部任务（GC、建映射）出现明显回落或长尖峰；
2. **FREE VB 不被耗尽**：GC 调度必须跟得上 Host 写入的 VB 消耗速率；
3. **建映射临时 buffer 不被填满**：建映射（Mapping Build）期间的 Host 写入信息暂存不能溢出（上限 2000×4KB）。

设计原则：**Latency Control 的本质不是“把 GC 压住”，而是对三类共享资源的消费者——Host Write、Mapping Build、GC——做带硬时限的仲裁**。慢环用 FREE VB 水线控制 GC 强度，快环用 temp buffer 水位约束建映射的忙窗口，抢占点选在 NAND 原子操作边界，峰值用多 CE 交错削掉。

---

## 2. 系统已知条件（原始输入）

1. NAND 结构：每个 CE 一个 DIE，每个 DIE 有 6 个 PLANE，每个 PLANE 有 243 个 PB，每个 PB 有 2136 条 WL。
2. 固件以 VB（Virtual Block）方式管理：一个 VB = 6 × total_CE 个 PB。
3. Host Write 直接写入的 VB 称为 HVB，为 SLC；GC target VB 为 TLC。
4. 缓冲资源紧张：Write 128KB、Read 96KB；建映射需 16KB（gather）+ 128KB（mapping table）两块 buffer；GC 需 72×4KB = 288KB 中转 buffer，以便一次 program 一个 TLC CE WL。
5. Host Write 每写入 2048×4KB 数据后需要建立一次映射，期间 Host 写入的信息暂存在临时 buffer，最大 2000×4KB。
6. 目标：Host Write 尽量快，FREE VB 不耗尽，第 5 条的临时 buffer 不被填满。

---

## 3. 会话中确认与补充的参数

| 参数 | 值 | 对设计的影响 |
|---|---|---|
| CE 组合 | 1 / 2 / 4 三种 | VB 容量、条带大小、交错能力 |
| VB 构成 | 所有 CE、所有 Plane 各取一个 PB | VB 总数 = 243，与 CE 数无关 |
| NAND 页大小 | 16KB | 一次 TLC CE-WL program = 72×4KB = 288KB 与之自洽 |
| SLC 时序 | tR=22µs，tPROG=77µs，tBERS=5ms | 决定 Host 写与 map 写成本 |
| TLC 时序 | tR=45µs，tPROG=335µs（3-pass 总时间），tBERS=7ms | C=1 也能稳态追平 Host 写 |
| 编程能力 | 支持 6-plane program；不支持 program suspend | 原子操作边界；GC 只能在 WL 边界让出 |
| 擦除能力 | 支持 multi-plane erase | 一个 VB 擦除 = 每 CE 一次 5~7ms，可跨 CE 并行 |
| NAND DMA | 每 16KB 搬运 = 35µs（约 457MB/s）；多 CE 共享同一 DMA 通道 | 所有 NAND 操作耗时 = DMA + 核时间；DMA 时间不随 CE 数缩放，成为全局瓶颈 |
| Host 接口 | HS400，实际约 350MB/s | 建映射周期 8MB ≈ 23ms |
| 容量 / OP | 用户区 91%，OP 9%；OP 另有用途 | 可用 FREE 池约 13~18 个 VB |
| L2P 粒度 | 4KB | 每 4KB 单元一条映射 |
| 映射表层级 | L1 存 Host data 的 PBA；L2 存 L1 的 PBA；L3 存 L2 的 PBA；L1/L2 每页 4KB、1024 条 | 建映射成本由触及的 L1 页数决定 |
| 映射表存储 | SLC | map 读 22µs、写 77µs |
| map 写回方式 | L1/L2 合并 program，尽量 16KB×6-plane | 随机建映射从 ~135ms 降到 ~47~50ms（含 DMA）的关键 |
| gather buffer | 16KB = 2048 × 8B（LBA 4B + PBA 4B） | 恰好等于一个 16KB NAND 页 |
| temp buffer | 2000×4KB 的逻辑地址（4KB 单元） | 建映射时限的唯一来源 |
| 建映射实测 | 3.5ms（顺序）~ 135ms（全随机） | 当前唯一硬冲突 |
| 建映射触发 | Host 与 GC 各自每 2048×4KB 触发一次 | Host+GC 同速时约每 11.7ms 一次 |
| GC 类型 | SLC→TLC 与 TLC→TLC | TLC→TLC 需 3 次 multi-plane 读 |
| GC 中转 buffer | 288KB，从 read/write/gather/mapping table 借用 | 三种运行模式的由来 |
| 电源丢失恢复 | rebuild 时恢复有效数据 | journal 方案的崩溃安全前提已具备 |
| 坏块率 | 待定 | 决定可用 FREE 池与水线数值 |

---

## 4. 资源账

### 4.1 VB 与容量

- VB 总数 = 243（每个 Plane 243 个 PB，每个 VB 每 Plane 取 1 个 PB），与 CE 数无关。
- HVB（SLC）容量：每 VB = 2136 WL × 6 Plane × total_CE × 16KB，即约 **200 × C MB**（C 为 CE 数）。
- TLC VB 容量 = HVB 的 3 倍。
- 稳态换算：GC 把 1 个 HVB 的数据搬入 1/3 个 TLC VB，回收 1 个 HVB，净消耗 1/3 个 VB。

| CE 数 | HVB 容量（约） | 物理容量（约） | 用户区 91%（约） |
|---|---|---|---|
| 1 | 200MB | 143GiB | 130GiB（128GiB 产品档） |
| 2 | 400MB | 286GiB | 260GiB |
| 4 | 800MB | 571GiB | 520GiB |

### 4.2 缓冲区清单

| Buffer | 大小 | 归属 | 与谁的冲突 |
|---|---|---|---|
| Write cache | 128KB | Host 写路径 | 占用总 RAM |
| Read cache | 96KB | Host 读路径 | 占用总 RAM |
| Gather | 16KB（2048 × 8B） | 建映射 | build 期间独占 |
| Mapping table | 128KB（32 个 4KB map 页） | 建映射 / 读路径查找 | build 期间独占 |
| GC transit | 288KB（72×4KB） | GC 活跃期 | 从 read/write/gather/map 借用 |
| Temp buffer | 2000×4KB 逻辑地址 | build 期间 Host 写入信息暂存 | 硬时限来源 |

### 4.3 关键换算

- 一次 TLC CE-WL program = 6 Plane × 3 页/WL × 16KB = 288KB = 72×4KB，与 GC transit buffer 精确吻合。
- 一次 SLC 6-plane program = 6 × 16KB = 96KB，128KB write cache 恰好覆盖一次单 CE 条带 + 余量。
- 一个 L1 页覆盖 1024 × 4KB = 4MB 用户数据。
- 16KB gather = 2048 × 8B，正好对应一个 2048×4KB 建映射周期，也正好是一个 16KB NAND 页。

---

## 5. 时序与带宽账

### 5.1 每 CE 的理论吞吐

| 操作 | DMA 时间 | NAND 核时间 | 合计 | 吞吐（每 CE） |
|---|---|---|---|---|
| SLC 6-plane program（96KB） | 6×35 = 210µs | 77µs | 287µs | ≈ 334MB/s |
| SLC 6-plane read（96KB） | 210µs | 22µs | 232µs | ≈ 414MB/s |
| TLC CE-WL program（288KB，18 页） | 18×35 = 630µs | 335µs | 965µs | ≈ 298MB/s |
| TLC CE-WL read（288KB，3 次读） | 3×210 = 630µs | 3×45 = 135µs | 765µs | ≈ 376MB/s |
| map 16KB 页写 | 35µs | 77µs | 112µs | — |
| map 16KB 页读 | 35µs | 22µs | 57µs | — |
| Multi-plane erase | 0 | 5~7ms | 5~7ms | 可跨 CE 并行 |

> DMA 模型：每 16KB 搬运 35µs（约 457MB/s），同一 CE 上 DMA 与核时间（tR/tPROG）串行；多平面操作只是把多次 16KB DMA 合并执行，总搬运时间不变。

### 5.2 建映射周期与 temp 预算

- 建映射周期：2048×4KB = 8MB，350MB/s 下约 **23ms** 一次。
- temp buffer 预算：2000×4KB ≈ 7.8MB，350MB/s 下约 **22ms** 填满。
- 注意：这两个时间都以“Host 持续以接口速率写入”为前提。DMA 修正后 build 本身（C=1 随机）约 **47~50ms**，已超过 22ms，因此稳态可持续速率必须低于接口速率（见 5.4），temp 的硬约束改写为 `R_host × T_build ≤ 7.8MB`（见 6.1）。

### 5.3 结论：瓶颈排序（DMA 修正后）

1. **共享 DMA 通道（约 457MB/s）是全局瓶颈**：每 8MB Host 数据的通道时间固定，不随 CE 数减少；Host+GC 全随机时每 8MB 需约 125ms 通道时间（见 5.4），多 CE 只摊薄核时间部分，收益有限。
2. **Mapping Build 的随机度依赖**：随机 build ≈ 47~50ms（C=1，含 DMA），同时是通道流量的最大消费者之一，仍是延迟与 temp 的硬冲突来源。
3. **缓冲借用冲突**：GC transit 288KB 与 write/read/gather/map 四个缓冲的共存问题。
4. **erase 内联风险**：若擦除进入 Host 写关键路径，直接打穿延迟预算（需预擦除池）。
5. **FREE VB 水线**：仅 OP=9% 且坏块预留较多时偏紧。

### 5.4 可持续速率推算过程（含 DMA）

**第 1 步：单次操作能力**（见 5.1 表）。

**第 2 步：把每 8MB（8192KB）Host 数据的消耗拆成“通道（DMA）时间”和“核时间”两部分**。共享 DMA 通道已确认，因此通道时间不随 CE 数缩放，核时间随 CE 数并行（除以 C），CPU 不随 CE 缩放：

| 消耗者（每 8MB） | 通道 DMA 时间（共享，不随 C 缩放） | 核时间（随 C 缩放） |
|---|---|---|
| Host 写 SLC | 8192KB → 512 × 35µs = **17.92ms** | 85.33 × 77µs = **6.57ms** |
| GC 搬移 | 读 8MB + 写 8MB = **35.84ms** | 读 85.33 × 22µs + 写 28.44 × 335µs = **11.41ms** |
| 建映射（每轮，全随机） | 读 map 8MB + 写 map 8MB = **35.84ms** | 读 1.88ms + 写 6.57ms = **8.45ms** |
| 建映射（每轮，顺序） | ≈ **0.1ms** | ≈ 0.1ms |

CPU：每轮 build 3~6ms（不随 C 缩放）。

**第 3 步：可持续速率 = 8MiB / 每 8MB 总时间，再与接口速率取小：**

```
T_per_8MB(C) = DMA_total（不随 C 缩放）+ core_total / C + CPU_total
R_sust(C) = min(接口 350MB/s, 8MiB / T_per_8MB(C))
```

其中 DMA_total 与 core_total 按 α 加权：α = GC 速率 / Host 速率（GC 空闲 α=0，同速 α=1）。C=1 全随机同速示例：DMA 17.92+35.84+2×35.84 = 125.44ms + 核 34.88ms + CPU 6~12ms ≈ 166~172ms/8MB → 8/166 ≈ **47MB/s**。

**第 4 步：结果表见 12.2（按共享 DMA 通道计算）。** 多 CE 只摊薄核时间部分，全随机场景 C=1→C=4 的收益仅约 20%。

**第 5 步：用于 30ms 准入预算**：`预算 = R_sust × 30ms × 安全系数(80%~90%)`。

---

## 6. 硬约束

### 6.1 建映射时限（temp 不溢出）

```
T_build × R_host ≤ 2000×4KB ≈ 7.8MB
```

共享 DMA 通道下，随机 build 的通道时间（35.84ms）不随 C 缩放，核时间被 CE 摊薄，因此 C=1/2/4 的 build 分别约 47~50 / 43~46 / 41~44ms，允许的瞬时 R_host 约 156 / 170 / 180MB/s。所有稳态可持续速率（12.2）均低于对应值，因此稳态 temp 不会满；build 期间若 Host 以接口全速突发仍会溢出，由 90% 水位门禁拦截。

### 6.2 FREE VB 不枯竭

```
R_GC ≥ R_Host（长期稳态）
EMERGENCY 水线 ≥ 最坏 GC 响应时延 × R_host / HVB容量 + 2
```

“2”代表 1 个在写 HVB + 1 个 GC target。NAND 整块才能擦除，所以最坏响应时延按整块搬移时间计算，而非按一个 WL。

### 6.3 单命令延迟上界

任何内联原子 NAND 操作（TLC CE-WL program 含 DMA 约 965µs、erase 5~7ms）不得超过 Host 命令延迟预算；超预算只能靠多 CE 交错规避，不能靠抢占（NAND 不支持 program suspend）。

---

## 7. 总体架构：两级控制环与优先级

### 7.1 优先级

```
Host Write > Mapping Build > GC
```

GC 的让出点只允许在 WL program 边界；Mapping Build 的让出点在 map 页/条带处理边界。

### 7.2 慢环：FREE VB 水线（迟滞控制 GC 强度）

示例水线（X=5，即坏块预留 5 个 VB 时，可用 FREE ≈ 13 个 VB）：

| 水线 | VB 数 | 动作 |
|---|---|---|
| GC_STOP | 11 | GC 停止 |
| GC_START | 9 | 后台 GC 开始 |
| GC_URGENT | 7 | 高强度 GC，可进入 Mode A（借 write cache） |
| GC_EMERGENCY | 5 | 前台 GC + Host 限速（设计目标：不触发） |

EMERGENCY=5 的依据（共享 DMA 通道）：整块搬移响应随 C 增大（C=1 ≈ 1.18s，C=2 ≈ 2.08s，C=4 ≈ 3.9s，通道时间随容量翻倍、核时间被 CE 摊薄）。期间 Host 按准入上限（约 283MB/s）写入的 HVB 数基本不变（约 1.4~1.7 个），加 1 个在写 HVB、1 个 GC target、1 个安全位 → 约 4.4~4.7，取 5。若准入上限允许 350MB/s 突发，应取 6。

### 7.3 快环：temp buffer 水位（约束 build 忙窗口）

- 每满 2048×4KB 触发 build；build 期间监控 temp 水位。
- 水位 > 60%：build 抢占优先级提升，GC 立即让出，build 不再让出给 Host 写。
- 水位 > 90%：Host 写节流（延迟接受新写命令）。
- 6-plane 合并生效后（含 DMA），C=1 仅 Host 全随机稳态下 temp 峰值约 69%（1375/2000），顺序场景约 15%；build 期间若 Host 突发到接口全速仍会溢出，由 90% 门禁拦截。

---

## 8. 缓冲借用协议

可借用总 RAM = 128 + 96 + 16 + 128 = 368KB。GC 的 288KB transit 不可能与所有缓冲共存，因此定义三种运行模式，模式切换只发生在 GC 的 WL program 边界：

| 模式 | write 128 | read 96 | gather 16 | map 128 | GC transit | Host 写粒度 | GC 粒度 |
|---|---|---|---|---|---|---|---|
| Host 常态 | 128 | 96 | 0 | 0 | 0 | 6-plane 96KB | 暂停 |
| GC Mode A（Host 空闲） | 80 | 0 | 0 | 0 | 288 | 4-plane 64KB | 6-plane 288KB |
| GC Mode B（Host 活跃） | 128 | 0 | 0 | 0 | 144 | 6-plane 96KB | 3-plane 144KB |
| Build | 128 | 96 | 16 | 128 | 0 | 6-plane 96KB | 暂停 |

要点：

- Mode A 从 write cache 借 48KB，Host 退到 4-plane program（64KB，含 DMA 约 217µs/次 ≈ 295MB/s）；NAND 有富余时吞吐影响很小。
- Mode B 用 3-plane TLC program（144KB：DMA 9×35 = 315µs + 335µs = 650µs，≈ 222MB/s），保住 Host 全速 6-plane（≈ 334MB/s）。
- GC 6-plane 满条带能力（288KB / 965µs）≈ 298MB/s。
- 任何 Mapping Build 请求到达 → GC 在 WL 边界暂停、归还借用，build 用完整 gather + map 跑完，GC 再按当前水位恢复 A 或 B。
- read cache 在 GC 期间被借走，Host 读直通 NAND（单页读含 DMA 约 57µs 级）；如需保读缓存，可把 transit 降到 240KB、GC 用 5-plane。

> 共享 DMA 通道下，Mode A/B 的“并行”收益主要来自核时间重叠（一个 CE 在 tPROG/tR 时另一个 CE 可被通道服务），通道本身仍是串行的；Host 写与 GC 的通道流量按 5.4 的表叠加。

---

## 9. Host Write 路径

- 128KB write cache 聚合数据，以“单 CE 6-plane SLC 条带”（96KB）为 program 原子单元；多 CE 用并发命令流水。
- CE≥2 时一次满 VB 条带（96KB × C）超过 128KB，原子单元定为单 CE 6-plane 条带，多 CE 并行。
- 若延迟预算非常紧，可配置更小粒度（如单 plane 16KB program）换取忙窗口缩短，代价是写放大；默认 6-plane。
- 每满 2048×4KB 触发 Mapping Build，数据信息（LBA）进入 temp buffer。

---

## 10. Mapping Build 设计

### 10.1 随机度问题的根因

一次 build 处理 2048 条映射。成本由触及的 L1 页数决定：

- 顺序写：2048 条落在 ≤2 个 L1 页 + 1 个 L2 页，读 2~3 页、写回 2~3 页 → ms 级（实测 3.5ms 吻合）。
- 全随机（跨满 136GB）：2048 条最多落在 2048 个不同的 L1 页（每页覆盖 4MB），L2 最多 34 页、L3 1 页。

```
T_build ≈ 触及的 L1 物理页数 × (读一页 + 写一页)
```

阈值计算（含 DMA）：每 16KB map 物理页读+写 ≈ 57+112 = 169µs，22ms 预算只够约 130 个物理页（约 520 个 L1 页、随机范围约 2GB 地址空间），超过即 temp 溢出风险。**随机场景下，把 map 就地折进 L1/L2/L3 若不做合并优化，在原理上守不住 temp 预算。**

实测 135ms 与“逐页写回 2000 次 × 112µs ≈ 224ms”同量级（未合并 + 未打包），说明当前 build 大概率未真正走到 16KB×6-plane 合并，或 map 区域物理布局不允许把同一条带的 6 页凑齐。这是实现问题，不是架构问题。

### 10.2 合并 program 后的新账

一次 build（8MB、2048 条全随机）触及约 2048 个 L1 页（4KB）= 约 512 个 16KB 物理页（4 合 1 打包）。按 6-plane 合并（含 DMA）：

- 写回：512 / 6 ≈ 85.33 次 × 287µs ≈ **24.5ms**
- 读取：85.33 次 × 232µs ≈ **19.8ms**
- NAND 小计 ≈ 44.3ms + L2/L3 + CPU 排序 3~6ms → **47~50ms**

C=1 仅 Host 全随机稳态（约 110MB/s）下，build 期间 temp 峰值 ≈ 110MB/s × 50ms ≈ 5.5MB ≈ 1375 条（69%）。**注意：DMA 修正后随机 build 已超过 22ms 接口时限，稳态不溢出的前提是准入速率被压到可持续速率以下（见 5.4）；若 Host 以接口全速突发，temp 会溢出，必须靠水位门禁。**

### 10.3 落地要求

1. **map 区域按“6 页条带”分配**：6-plane program 要求同一 WL 的 6 个 16KB 页分属 6 个 plane。map 页按条带组织，每积满一条带（96KB）才 program；不足一条带时在 128KB 缓存里攒着，不逐页写回。
2. **build 以条带为处理单位分批执行**：128KB map 缓存装 8 个 16KB 页，可放“当前条带 6 页 + 下一波预读”，读-改-写流水；条带间检查 Host 是否有 pending 写命令并让出；build 期间可借用 read cache 96KB 做第二波缓冲。
3. **水位门控保留为安全网**：60% / 90% 两级（见 7.3）。
4. **GC relocation 的 build 排队在 Host 之后**：Host build 有同步语义与 temp 预算约束，永远优先；GC 的映射更新无 Host 同步要求，排队即可，FREE 池吸收延迟。

### 10.4 方案对比：就地更新 vs journal

| 维度 | 方案 A：就地更新 + 6-plane 合并 + 门控 | 方案 B：journal 提交/合并解耦 |
|---|---|---|
| build 同步耗时 | 47~50ms（随机，含 DMA） | 0.5~2ms |
| temp 峰值 | 约 69%（C=1 稳态） | 约 10% |
| 读路径 | 零改动，L1 即权威 | 需 RAM 索引 + 最多 1 次 SLC 读回溯 |
| 电源丢失 | 无新增风险 | 需 journal 落盘后 ack + replay（rebuild 可兜底） |
| 实现复杂度 | 低（修合并逻辑即可） | 中（新增 journal 区域、索引、恢复流程） |
| 持续随机吞吐 | 相同（由 map 带宽决定） | 相同 |
| 延迟平滑度 | 顺序场景好；随机场景靠门控 | 最优，突发吸收好 |

> 共享 DMA 通道下 journal 的优势进一步放大：同步提交只消耗 16KB 通道流量（约 0.035ms），而就地合并每轮要 35.84ms 通道流量且不随 CE 缩放，这部分可以整体移到后台空闲期。

### 10.5 journal 方案细节（作为升级路径）

- 16KB gather = 2048 × 8B = 正好一个 NAND 页，天然作为 journal 页；满了一次 program（SLC 77µs / TLC 335µs）。
- 同步 build = 1 次 program + RAM 更新 ≈ 0.5~2ms，与随机度无关。
- 后台合并：空闲时把 journal 条目折入 L1，每次会话有界（如 8ms 或 64 个 L1 页），可被 Host 命令和下一次提交抢占。
- 读路径：temp buffer（2000×4B LBA）升级为“未合并轮的 RAM 索引”；命中则 PBA 从 journal 页拿（刚写完，大概率在 128KB map 缓存，最坏 1 次 SLC 读 22µs）；未命中走正常 L1。
- 强制约束：新的一轮提交时，上一轮必须已合并完；合并跟不上的表现是 temp 水位上涨，门控/限速自然生效，读代价恒定。
- 电源丢失：journal 页落盘后才 ack，启动时 replay 最近一轮 + L1 作为 checkpoint；rebuild 作为兜底。

---

## 11. GC 调度设计

### 11.1 状态机

```
IDLE → SELECT → PREPARE → COPY（按 CE 逐 WL）→ RECYCLE → IDLE
```

- SELECT：选 victim（无效页比例最高优先）与空闲 TLC target。
- PREPARE：分配/借用 288KB transit；Host 忙时停在 PREPARE 并释放借用，不长期霸占。
- COPY：原子单元 = 一次 TLC CE-WL program（288KB）；期间可对其它 CE 发 Host 写或预读下一块（transit 双缓冲，让读与 program 重叠）。
- RECYCLE：整块擦除（multi-plane erase，5~7ms/CE），释放回 FREE。

### 11.2 预擦除池

- erase 5~7ms/PB，即使支持 multi-plane，也不应内联进 Host 写路径。
- 维护预擦除池 ≥ 2 个 VB，VB 全部无效后在 Host 空闲间隙擦除；分配器永远从预擦除池取块。
- C=1 下若必须擦且 Host 正活跃，接受一次 5~7ms 尖峰，或拖到 URGENT 水线再处理。

### 11.3 victim 选择与 TLC→TLC

- 统一按“无效页比例最高优先”，最小化搬移量与 WAF。
- TLC→TLC 的读是 3 次 multi-plane read（含 DMA 约 765µs/CE-WL），用乒乓缓冲让读与写重叠；仅在无效比例足够高（建议 ≥50%）时做。
- SLC→TLC 优先回收已写满的 HVB。

### 11.4 仲裁规则

- 慢环（FREE VB 水线）决定 GC 是否运行与强度；快环（temp 水位）决定 build 是否抢占。
- Host 命令到达 → GC 从 Mode A 退回 Mode B 或暂停；Mapping Build 触发 → GC 暂停，进 Build 模式；build 完成 → 回到 GC。
- GC 搬移产生的映射更新（每 2048×4KB 一次 build）排入 Host build 之后，Host build 永远优先。

---

## 12. 推荐参数汇总

### 12.1 水线（示例，X=5）

| 水线 | VB 数 | 动作 |
|---|---|---|
| GC_STOP | 11 | GC 停 |
| GC_START | 9 | 后台 GC |
| GC_URGENT | 7 | Mode A，借 write cache |
| GC_EMERGENCY | 5 | 前台 GC + Host 限速 |

可用 FREE ≈ 243 − 221（用户）− 2（系统区）− 2（预擦池）− X（坏块预留）≈ 18 − X。坏块率确认后回填 X，公式不变。

EMERGENCY 的推导见 7.2：若准入上限允许 350MB/s 突发，EMERGENCY 应取 6。

### 12.2 可持续速率（DMA 修正后、共享 DMA 通道，6-plane 合并生效，估算）

| 场景 | C=1 | C=2 | C=4 |
|---|---|---|---|
| 仅 Host，顺序 | ~286MB/s | ~324MB/s | ~347MB/s |
| 仅 Host，全随机 | ~110MB/s | ~122MB/s | ~129MB/s |
| Host+GC 同速，顺序 | ~101MB/s | ~114MB/s | ~122MB/s |
| Host+GC 同速，全随机 | **~47MB/s** | **~53MB/s** | **~56MB/s** |

- 推算过程见 5.4；前提：共享 DMA 通道（已确认）、6-plane 合并 100% 达成、4 合 1 打包、单 CE 上 DMA 与核时间串行。
- 共享通道下 DMA 时间不随 CE 缩放，CE 并行只改善核时间部分，因此多 CE 收益有限（全随机场景 C=1→C=4 仅提升约 20%）。
- Host+GC 全随机时，每 8MB 的通道时间为 125.4ms，占总时间约 75%~85%，系统处于 DMA-bound 状态。
- 对应 30ms 准入预算（C=1/2/4）：Host+GC 全随机 ≈ 1.4/1.6/1.7MB 每窗口，仅 Host 全随机 ≈ 3.3/3.7/3.9MB，顺序 ≈ 8.6/9.7/10.4MB。预算建议乘 80%~90% 安全系数。

### 12.3 门控阈值

| 水位 | 阈值 | 动作 |
|---|---|---|
| Temp 低 | < 60% | build 正常让出 |
| Temp 中 | 60% ~ 90% | build 不让出，GC 暂停 |
| Temp 高 | > 90% | Host 写背压，直至回落 |

触发周期保持 2048×4KB 不变（与 16KB gather/journal 页天然对齐）。

---

## 13. 验证实验

在 build 内统计两个量：

1. **每次 build 触及的 16KB map 物理页数**；
2. **实际发出的 program 次数**。

判定：

- program 次数 ≈ 触及页数 → 未合并，修条带分配与分批逻辑；
- program 次数 ≈ 触及页数 / 6 → 合并已生效；
- 若 T_build 与触及页数近似线性，则“build 成本由 L1 散开程度决定”的模型成立，可持续速率表可用实测值回填。

另需验证 **DMA 模型**：统计每次 NAND 操作的 DMA 页数与实测耗时，确认 35µs/16KB 是否成立（是否含命令/地址阶段开销），并确认多平面 DMA 是否可与其它 CE 的操作重叠。

---

## 14. 待确认事项

1. **坏块率**：决定 X（坏块预留 VB 数）与可用 FREE 池，直接影响水线数值。
2. **Host 写延迟目标**（平均 / P99）：建议先测基线（P50/P99 直方图），起步预算写命令 P99 ≤ 2ms、读命令 P99 ≤ 1ms。
3. **L1/L2 的 4KB 页在 16KB 物理页中的打包方式**（4 合 1）是否已确认，以及 map 区域当前是否已按 6-plane 条带分配。
4. **电源丢失流程细节**：rebuild 的扫描范围与耗时，决定 journal 升级时的 replay/rebuild 分工。
5. **DMA 时序实测**：35µs/16KB 是带宽型（按字节线性）还是每笔传输的固定开销？若是固定开销，合并成更大的 DMA 块能直接减少通道时间；多平面 DMA 是否可与其他 CE 的核时间重叠。

---

## 15. 会话演进与决策记录

| 轮次 | 关键输入 | 结论/决策 |
|---|---|---|
| 1 | 原始条件（VB、缓冲、建映射周期、temp 上限） | 提出三级优先级 + 两级控制环（FREE VB 水线 / temp 水位）+ 原子边界抢占的框架 |
| 2 | 参数回填（CE、NAND 时序、L2P 结构、OP、坏块、TLC→TLC） | 数值化：带宽账、水线表、缓冲借用协议（Mode A/B） |
| 3 | 建映射实测 3.5~135ms，受随机度影响 | 定位根因（L1 页散开），提出 journal 提交/合并解耦方案 |
| 4 | 顾虑 journal 的读路径回溯；mapping table 为 SLC | 给出 RAM 索引 + 合并滞后 ≤1 轮方案；对比后倾向就地更新 + 门控 |
| 5 | L1/L2 合并 program（尽量 16KB×6-plane）；rebuild 恢复有效数据 | 定稿：就地更新 + 保证 6-plane 合并 + 水位门控为当前路线，journal 作为升级路径（电源丢失障碍已解除） |
| 6 | 30ms 内限收 Host data（参考 FREE VB 与 temp 水线）；GC 借 write cache，build 不全占 table cache | 定稿准入控制 + 缓冲切分（GC 288KB 6-plane / build 80KB） |
| 7 | 询问可持续速率计算方法 | 建立“每 8MB 资源账 + 速率公式”模型 |
| 8 | 补充 NAND DMA：每 16KB = 35µs | 全部时序与速率表按 DMA 修正重算；C=1 下 NAND+DMA 成为上限 |
| 9 | 补充：多 CE 共享同一 DMA 通道 | 速率表按共享通道重算：CE 并行收益大幅缩水，DMA 通道成为全局瓶颈，EMERGENCY 水线不变 |

---

## 16. 结论

1. 共享 DMA 通道（≈457MB/s）是全局瓶颈：Host+GC 全随机时每 8MB 需约 125ms 通道时间，C=2/4 只摊薄核时间部分，吞吐仅比 C=1 提升约 10~20%。map 流量（含 GC 时每 8MB 共 32MB）是最大的通道消费者，减少 map 搬移量、提高 DMA 合并效率的优化优先级最高。
2. **当前路线（推荐先实施）**：就地更新 + 保证 16KB×6-plane 合并 program + temp 水位门控 + 预擦除池 + 30ms 准入控制。随机 build 从 ~135ms 降到 ~47~50ms（含 DMA），稳态可持续速率与准入预算见 12.2。
3. **升级路线**：若产品对随机写延迟尖峰有硬指标，把“合并”降级为后台任务、同步只留 journal 落盘（1 次 16KB program 含 DMA 约 112µs），rebuild 兜底 + replay 快速恢复，升级成本小。
4. 所有数值参数（水线、速率表、门控阈值、30ms 准入预算）以验证实验的实测值为准（含 DMA 实测），公式不变。
