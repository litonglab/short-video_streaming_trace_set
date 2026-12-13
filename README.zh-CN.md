<h1 align="center">短视频流媒体轨迹集</h1>

<p align="center">
  <a href="https://github.com/litonglab/XPlayer"><img src="https://img.shields.io/badge/NSDI%20%2727-Amphi-0f766e" alt="Amphi NSDI ’27"></a>
  <a href="https://github.com/litonglab/XPlayer/tree/main/third_party"><img src="https://img.shields.io/badge/XPlayer-Traces-2563eb" alt="XPlayer traces"></a>
  <a href="#数据集"><img src="https://img.shields.io/badge/Paths-89-397642" alt="89 network paths"></a>
  <a href="#数据集"><img src="https://img.shields.io/badge/Videos-100-555" alt="100 videos"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/litonglab/short-video_streaming_trace_set" alt="Apache 2.0 许可证"></a>
</p>

<p align="center">
  <a href="#数据集">数据集</a> ·
  <a href="#使用方法">使用方法</a> ·
  <a href="#数据分布">数据分布</a> ·
  <a href="#隐私">隐私</a> ·
  <a href="README.md">English</a>
</p>

[Amphi](https://github.com/litonglab/XPlayer) 使用这套轨迹回放网络条件的变化，并模拟用户何时滑动到下一条视频。数据来自实际短视频服务的请求日志和播放日志。

## 数据集

| 输入 | 数量 | 时长 | 文件 |
| --- | ---: | ---: | --- |
| Wi-Fi 路径 | 56 | 120.569–234.984 秒 | [wifi/](trace_set/wifi/) |
| 蜂窝网络路径 | 33 | 120.679–234.585 秒 | [cellular/](trace_set/cellular/) |
| 观看时长分布 | 100 | 10.169–29.967 秒 | [switch_trace/](trace_set/switch_trace/) |

网络路径的时长取自 RTT 轨迹的回放周期。视频时长指视频的完整长度。100 份分布共汇总了 **10,222,512 次观看记录**。

每条路径包含下行包轨迹（`.down`）、上行包轨迹（`.up`）和往返时延轨迹（`.rtt`）。两种网络独立编号，Wi-Fi 的 `00` 和蜂窝网络的 `00` 没有实测配对关系。

## 使用方法

查看第一条 Wi-Fi 路径的 RTT 采样和视频 1 的观看时长分布。

```bash
git clone https://github.com/litonglab/short-video_streaming_trace_set.git
cd short-video_streaming_trace_set
head -n 5 trace_set/wifi/00.rtt
head -n 4 trace_set/switch_trace/video_1.txt
```

[格式指南](docs/zh-CN/formats.md)解释了这两个样本，并给出观看概率的计算示例。复现论文实验请使用 [XPlayer 锁定的轨迹版本](docs/zh-CN/formats.md#在-xplayer-中使用)。

## 数据分布

点击任一图片可打开 PDF。第一行依次展示各条网络路径的带宽、平均 RTT 和 RTT 波动。

<p align="center">
  <a href="figures/bbb_trace_bandwidth_cdf.pdf"><img src="figures/bbb_trace_bandwidth_cdf.png" width="32%" alt="带宽累积分布"></a>
  <a href="figures/bbb_trace_rtt_mean_cdf.pdf"><img src="figures/bbb_trace_rtt_mean_cdf.png" width="32%" alt="平均 RTT 累积分布"></a>
  <a href="figures/bbb_trace_rtt_variation_cdf.pdf"><img src="figures/bbb_trace_rtt_variation_cdf.png" width="32%" alt="RTT 波动累积分布"></a>
</p>

第二行依次展示视频时长、每条视频的观看次数和用户观看时长。

<p align="center">
  <a href="figures/video_duration_hist.pdf"><img src="figures/video_duration_hist.png" width="32%" alt="视频时长"></a>
  <a href="figures/total_views_hist.pdf"><img src="figures/total_views_hist.png" width="32%" alt="每条视频的观看次数"></a>
  <a href="figures/watch_duration_hist.pdf"><img src="figures/watch_duration_hist.png" width="32%" alt="用户观看时长"></a>
</p>

## 隐私

包时间戳相对于各自轨迹的起点，观看时长按视频汇总。公开文件不含原始会话、用户和设备标识、网络标识、位置或原视频映射。

[mpshell](https://github.com/Lazy-Tag/mpshell) · [实验指南](https://github.com/litonglab/XPlayer/blob/main/docs/zh-CN/experiments.md) · [Apache 2.0 许可证](LICENSE)
