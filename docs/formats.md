# Trace formats

[简体中文](zh-CN/formats.md) · [Dataset](../README.md)

## Network paths

One path consists of three files with a common ID. For example, Wi-Fi
path 00 has [uplink](../trace_set/wifi/00.up), [downlink](../trace_set/wifi/00.down)
and [RTT](../trace_set/wifi/00.rtt) files.

The packet schedules use Mahimahi timestamps in milliseconds from the start
of replay. Each line represents one delivery opportunity for a 1500-byte
packet. The first four downlink timestamps are `1, 3, 5, 6` ms. Count the
lines in a one-second interval and multiply by 12,000 for the nominal rate
in bits per second. Multiple packets can share a timestamp.

The RTT file begins with a format marker and a replay period in milliseconds.
Each sample gives the elapsed time followed by the full round-trip delay.

```text
rtt-trace-v1
loop_ms 139506
0 54
863 25
1263 51
```

The RTT starts at 54 ms, drops to 25 ms at 863 ms and changes to 51 ms at
1263 ms. [mpshell](https://github.com/Lazy-Tag/mpshell) rounds half the RTT
up to whole milliseconds for each direction. The schedule cycles every
139.506 seconds.

## Viewing time

The first line of [video_1.txt](../trace_set/switch_trace/video_1.txt) gives
the video length in seconds. The following rows give a viewing time in
seconds and the number of observations at that time.

```text
22.987
0.001 4
0.002 6
0.003 6
```

To estimate the fraction of viewers who watched at least five seconds,
sum the counts at or above five seconds and divide by the total count.
Run this from the trace repository root.

```bash
awk 'NR > 1 { total += $2; if ($1 >= 5) watched += $2 }
     END { printf "%d / %d = %.2f%%\n", watched, total, 100 * watched / total }' \
    trace_set/switch_trace/video_1.txt
```

The result is `324573 / 764697 = 42.44%`. The first line is excluded because
it gives the video length, not an observation.

## Use with XPlayer

For the paper experiments, let XPlayer fetch its pinned submodules. Run these
commands from the directory where you want to clone XPlayer.

```bash
git clone https://github.com/litonglab/XPlayer.git
cd XPlayer
./install.sh
./script/run_test.py -m 1
```

[XPlayer’s pairing code](https://github.com/litonglab/XPlayer/blob/main/script/experiments/traces.py)
takes each path in turn and uses a seeded draw to select an eligible path
of the other type. A path may serve as a peer more than once. Each group
therefore has two paths even though the dataset has no recorded pairings.

| Dataset revision | Wi-Fi uplink | Cellular uplink |
| --- | --- | --- |
| [XPlayer snapshot](https://github.com/litonglab/short-video_streaming_trace_set/tree/05eb80d2fcf4a0600c3a21bafd025f2f0bcd0c11) | Mirrors downlink | Mirrors downlink |
| [Dataset main](https://github.com/litonglab/short-video_streaming_trace_set/tree/main) | Mirrors downlink | Independent schedule |

To use the independent cellular uplinks, clone the dataset as described in
[Usage](../README.md#usage) alongside XPlayer. From the XPlayer root, pass
the directory containing `wifi/`, `cellular/` and `switch_trace/`.

```bash
./script/run_test.py -m 1 --network-trace-dir "$PWD/../short-video_streaming_trace_set/trace_set"
```

This changes the inputs for that run and leaves the submodule checkout intact.
