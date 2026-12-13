# 轨迹文件格式

[English](../formats.md) · [数据集](../../README.zh-CN.md)

## 网络路径

每条路径对应三个同名文件。例如，Wi-Fi 路径 00 包含[上行轨迹](../../trace_set/wifi/00.up)、[下行轨迹](../../trace_set/wifi/00.down)和 [RTT 轨迹](../../trace_set/wifi/00.rtt)。

包轨迹采用 Mahimahi 格式，时间戳从回放起点开始计算，单位为毫秒。每行表示一次发送 1500 字节数据包的机会。下行文件的前四个时间戳为 `1、3、5、6` ms。统计一秒内的行数并乘以 12,000，即可得到以 bit/s 计的标称速率。同一毫秒内可以有多次发送机会。

RTT 文件以格式标记和回放周期开头。后续每行依次记录相对时间和完整的往返时延，单位均为毫秒。

```text
rtt-trace-v1
loop_ms 139506
0 54
863 25
1263 51
```

初始 RTT 为 54 ms，在第 863 ms 降到 25 ms，在第 1263 ms 变为 51 ms。[mpshell](https://github.com/Lazy-Tag/mpshell) 将 RTT 除以二并向上取整，作为每个方向的单向时延。整条 RTT 轨迹每 139.506 秒循环一次。

## 观看时长

[video_1.txt](../../trace_set/switch_trace/video_1.txt) 的首行是视频总时长，单位为秒。后续每行依次记录观看时长（秒）和对应的观看次数。

```text
22.987
0.001 4
0.002 6
0.003 6
```

要计算观看至少 5 秒的比例，先累加观看时长大于等于 5 秒的次数，再除以全部观看次数。在轨迹仓库根目录执行以下命令。

```bash
awk 'NR > 1 { total += $2; if ($1 >= 5) watched += $2 }
     END { printf "%d / %d = %.2f%%\n", watched, total, 100 * watched / total }' \
    trace_set/switch_trace/video_1.txt
```

结果为 `324573 / 764697 = 42.44%`。首行的 22.987 表示视频长度，计算次数时需要跳过。

## 在 XPlayer 中使用

复现论文实验时，由 XPlayer 安装脚本获取锁定的子模块版本。在准备存放 XPlayer 的目录执行以下命令。

```bash
git clone https://github.com/litonglab/XPlayer.git
cd XPlayer
./install.sh
./script/run_test.py -m 1
```

[XPlayer 的配对逻辑](https://github.com/litonglab/XPlayer/blob/main/script/experiments/traces.py)依次选取每条路径，根据随机种子从另一类网络中抽取一条满足条件的路径。同一条路径可以多次作为配对路径。因此，每个实验组包含两条路径，具体的组合由实验脚本生成。

| 数据版本 | Wi-Fi 上行 | 蜂窝上行 |
| --- | --- | --- |
| [XPlayer 实验版本](https://github.com/litonglab/short-video_streaming_trace_set/tree/05eb80d2fcf4a0600c3a21bafd025f2f0bcd0c11) | 与下行相同 | 与下行相同 |
| [数据集主分支](https://github.com/litonglab/short-video_streaming_trace_set/tree/main) | 与下行相同 | 独立上行轨迹 |

要使用独立的蜂窝上行轨迹，按[使用方法](../../README.zh-CN.md#使用方法)将数据集克隆到与 XPlayer 同级的目录。然后在 XPlayer 根目录传入包含 `wifi/`、`cellular/` 和 `switch_trace/` 的目录。

```bash
./script/run_test.py -m 1 --network-trace-dir "$PWD/../short-video_streaming_trace_set/trace_set"
```

该参数只影响本次运行，XPlayer 的子模块版本保持不变。
