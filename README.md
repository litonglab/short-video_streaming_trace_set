<h1 align="center">Short-Video Streaming Trace Set</h1>

<p align="center">
  <a href="https://github.com/litonglab/XPlayer"><img src="https://img.shields.io/badge/NSDI%20%2727-Amphi-0f766e" alt="Amphi NSDI ’27"></a>
  <a href="https://github.com/litonglab/XPlayer/tree/main/third_party"><img src="https://img.shields.io/badge/XPlayer-Traces-2563eb" alt="XPlayer traces"></a>
  <a href="#dataset"><img src="https://img.shields.io/badge/Paths-89-397642" alt="89 network paths"></a>
  <a href="#dataset"><img src="https://img.shields.io/badge/Videos-100-555" alt="100 videos"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/litonglab/short-video_streaming_trace_set" alt="Apache 2.0 license"></a>
</p>

<p align="center">
  <a href="#dataset">Dataset</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#distributions">Distributions</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

[Amphi](https://github.com/litonglab/XPlayer) uses this collection to replay
changing network conditions and model when viewers swipe to the next video.
The data comes from request and playback logs of a production short-video service.

## Dataset

| Input | Count | Duration | Files |
| --- | ---: | ---: | --- |
| Wi-Fi paths | 56 | 120.569–234.984 s | [wifi/](trace_set/wifi/) |
| Cellular paths | 33 | 120.679–234.585 s | [cellular/](trace_set/cellular/) |
| Viewing-time distributions | 100 | 10.169–29.967 s | [switch_trace/](trace_set/switch_trace/) |

Network duration is the RTT replay period. For a video, duration is its full
length. The 100 distributions summarize **10,222,512 viewing observations**.

Each path has a downlink schedule (`.down`), an uplink schedule (`.up`) and a
round-trip delay trace (`.rtt`). Path IDs are local to each network type.
Wi-Fi `00` and cellular `00` do not identify a measured pair.

## Usage

Inspect the first RTT samples and the viewing-time distribution for video 1.

```bash
git clone https://github.com/litonglab/short-video_streaming_trace_set.git
cd short-video_streaming_trace_set
head -n 5 trace_set/wifi/00.rtt
head -n 4 trace_set/switch_trace/video_1.txt
```

The [format guide](docs/formats.md) explains both samples and shows how to
calculate viewing probabilities. To reproduce the paper’s experiments, use
[XPlayer’s pinned inputs](docs/formats.md#use-with-xplayer).

## Distributions

Select any plot to open its PDF. The first row compares bandwidth, mean RTT
and RTT variation across network paths.

<p align="center">
  <a href="figures/bbb_trace_bandwidth_cdf.pdf"><img src="figures/bbb_trace_bandwidth_cdf.png" width="32%" alt="Bandwidth CDF"></a>
  <a href="figures/bbb_trace_rtt_mean_cdf.pdf"><img src="figures/bbb_trace_rtt_mean_cdf.png" width="32%" alt="Mean RTT CDF"></a>
  <a href="figures/bbb_trace_rtt_variation_cdf.pdf"><img src="figures/bbb_trace_rtt_variation_cdf.png" width="32%" alt="RTT variation CDF"></a>
</p>

The second row shows video duration, observations per video and viewing time.

<p align="center">
  <a href="figures/video_duration_hist.pdf"><img src="figures/video_duration_hist.png" width="32%" alt="Video duration"></a>
  <a href="figures/total_views_hist.pdf"><img src="figures/total_views_hist.png" width="32%" alt="Observations per video"></a>
  <a href="figures/watch_duration_hist.pdf"><img src="figures/watch_duration_hist.png" width="32%" alt="Viewing time"></a>
</p>

## Privacy

Packet timestamps are relative to each trace. Viewing times are aggregated
by video. The release omits raw sessions, user and device identifiers, network
identifiers, locations and mappings to the original videos.

[mpshell](https://github.com/Lazy-Tag/mpshell) · [Experiment guide](https://github.com/litonglab/XPlayer/blob/main/docs/experiments.md) · [Apache 2.0 license](LICENSE)
