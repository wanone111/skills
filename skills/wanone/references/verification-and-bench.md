# 验证、压测打假与硬件取证

- **三值裁决**：验证结论仅限 `VERIFIED / NOT VERIFIED / INCONCLUSIVE`，**`INCONCLUSIVE` 永不算通过**；禁放宽完成谓词凑过关。
- **压测打假（7 项硬门槛）**：
  1. 单独不计入报告的 run 做 profiling，并查**压测端是否先饱和**；说不清瓶颈（limiter）即 `INCONCLUSIVE`。
  2. 对比双方必须先调优（禁拿默认 debug/未调参状态比选型）。
  3. 用物理带宽或阿姆达尔定律做算术反证，超理论上限说明测到了缓存/空跑/bug。
  4. 统计错误率并验输出正确性（拒绝响应往往极快）。
  5. 每边至少 5 轮 **A/B/A/B 交错跑**抵消预热与噪声，报中位数与范围。
  6. 微基准必附端到端占比，说明对真实系统是否重要。
  7. 确认真实工作发生在计时区内（防懒求值、未 await、JIT 死代码消除）。
- **指标爬坡（Hillclimb）与长跑账本**：冻结压测 harness 前先用好/坏对照负载验证灵敏度并打印 `error count + work done`；停止条件绑死“目标阈值 + 最少迭代次数”防撞大运早停；每次单假设单提交（禁 `git add -A`），未过噪声全量 revert，**简化代码且保住指标必留**；长跑维护只追加 `decisions.tsv`（`ts / phase / decision / why / evidence / result`，证据仅填指针禁自然段，错判只追加新行 `supersede` 禁改写历史），交付前对照真实 `transcript` 核实证据指针。
- **大日志与离线取证**：只读诊断不顺手改码；大产物（rosbag 导出、MCU 采样、profile/trace）**先转 SQLite（每帧/采样一行）并下放子代理查**，主线程只收压缩结论；热点未落到 `file:symbol:line` 不算定位完成。
- **高危离散状态机/RTL 形式化校验**（PX4 模式/Failsafe 选 TLA+，FPGA 握手/仲裁/CDC 选 SVA+sby，MCU 无锁/ISR 选 CBMC；连续控制律不适用）：原子步对齐源码，交付前**故意破坏真代码一次证实检查器必败**，并记 `sync commit` 防后续模型漂移。
