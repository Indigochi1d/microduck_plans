---
id: src-20261130-microduck-repo
kind: source
status: distilled
created: 2026-11-30
updated: 2026-11-30
captured_from: repo
captured_at: 2026-11-30
source_url: https://github.com/pollen-robotics/microduck
source_rev: "microduck 4024f6e (2026-11-25), microduck_rl 0daab16 (2026-11-10)"
tags: [microduck, repo, hardware, pet-detect, autod, mapd]
---

# microduck 공식 레포 스냅샷 (2026-11-30)

## Summary
- `pollen-robotics/microduck`(로봇 소프트웨어)와 `pollen-robotics/microduck_rl`(정책 학습)를 shallow clone해서 읽었다.
- 이 계획에 쓰인 사실의 원문 위치와 발췌를 남긴다. 해석은 아래 literature 노트에서 한다.

## Raw Content

### 하드웨어, 구조
| 파일 | 발췌 / 요지 |
|------|-------------|
| `README.md` | "About 25 cm and 800 g of robot, run by a handful of daemons on a Rockchip RK3566: a 50 Hz control loop driving fifteen servos from neural policies, the radios and the camera" |
| `docs/faq.md` | "The board is a Radxa Zero 3 — the NPU takes a small detector and little more" |
| `docs/design/architecture.md` | 데몬: robotd(모터, 50Hz), mediad(camera/mic, WebRTC), tofd(head ToF 8×8), mapd(map), autod(autonomous brain), padd, btd, configd, updaterd. "most ducks have no sensor fitted at all"(ToF 관련 문장) |
| `docs/ideas/autonomous_behavior.md` | "The RK3566 has a 0.8 TOPS INT8 NPU", "IMX219 ~62° HFOV" |
| `docs/project/media-bringup.md` | 카메라 오버레이 `radxa-zero3-rpi-camera-v2.dtbo` |
| `deploy/robotd.toml` `[audio]` | "ALSA playback device — the TLV320AIC3104 codec", "The mic worker captures from `<device>,0`", "All optional equipment: a board without the codec walks identically and stays quiet" |

### 마이크와 pet-detect
| 파일 | 발췌 / 요지 |
|------|-------------|
| `pet-detect/README.md` | "A tiny audio classifier that hears when the robot's head is being scratched (the onboard mic sits there). ~20 KB CNN over 40-band log-mel windows, sub-millisecond inference." 녹음: `arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 30 /tmp/petting_01.wav` |
| `pet-detect/src/lib.rs` | `SAMPLE_RATE=16000`, `N_FFT=512`, `HOP=160`, `WIN=400`, `N_MELS=40`, `WINDOW_FRAMES=100`, `FMAX=8000`. 기본 stride `WINDOW_SAMPLES/4`, enter 0.95 / exit 0.85. 추론 결과는 `probs[1]`만 사용 |
| `pet-detect/src/bin/features.rs` | "the Python training script extracts features THROUGH this binary, so the model always trains on exactly what the robot computes". 기본 stride 50% |
| `pet-detect/training/train.py` | `TinyAudioCNN`: Conv2d(1→8)+BN+ReLU+MaxPool, Conv2d(8→16)+BN+ReLU, AdaptiveAvgPool, Linear(16→2), softmax. `data/normal`=0, `data/petting`=1. 창 단위 80/20 랜덤 분할, Adam 1e-3, batch 32, 1000 epoch, ONNX opset 18 |
| `pet-detect/src/worker.rs` | SoundSentry: ~32ms 프레임 RMS, 주변 바닥 소음 적응. `on_thresh = floor*6`, `off_thresh = floor*3`. 분류기는 낮은 문턱(3배)에서 켜짐 |
| `pet-detect/src/bin/detect.rs` | 표준입력 16bit PCM → `<ts_ms>\t<p>\t<state>` 출력. `--model`, `--stride`, `--threshold`, `--exit-threshold` |

### autod, mapd
| 파일 | 발췌 / 요지 |
|------|-------------|
| `docs/design/autonomous.md` §4 | 상태: Chill, LookAround, Wander, TurnInPlace, Zoomies, Stretch, Ruffle, Dance, Sneeze, GroundPick, Nap, Petted, Laser, BallPlay. "The duck's own sounds never count: anything heard within 1.5 s of the brain asking for a sound ... is dropped" |
| `docs/design/autonomous.md` §7 | "Going somewhere on purpose. Planning a path on the grid around what the map knows ... Goals are still straight lines." |
| `docs/design/mapping-design.md` §1 | "The ToF is a cane, not a lidar. 64 zones over 45°, ... median range of 0.42–0.56 m and a 90th percentile under 1 m" |
| `docs/design/mapping-design.md` §8 | "Planning on the grid (`go there`) — a client of `map.grid` and `map.status`, in the autonomy layer, not here." |
| `autod/src/brain.rs` | `Heard::Noise`(sharp transient), `Heard::Voice` |
| `duck-ipc-proto/src/lib.rs` | `robot.move`, `robot.head`, `robot.look`, `robot.do`, `robot.mouth`, `robot.sound`, `robot.pose` |
| `docs/robot/simulation.md` | `scripts/duck-sim`: 실제 데몬을 MuJoCo 몸에 연결 |

### 찾지 못한 것
- 충전 도킹 관련 문서나 코드 (`dock`, `charging` 검색 결과 없음)

## Derived Into
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]
