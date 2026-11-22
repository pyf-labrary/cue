# Cue · 2026-05-20 调研报告（ElevenLabs 接入评估 + 音频 Provider 选型）

**日期**：2026-05-20
**仓库**：<https://github.com/pyf-labrary/cue>
**线上**：<https://pyf-labrary.github.io/cue/>
**承接对象**：用户对乐器试听音质的反馈——"SoundFont 采样没感情、不好听"，以及"`violin-real.mp3` 像是 MiniMax 生成的小提琴+人声合唱"
**性质**：纯调研 + 选型结论，本次未改代码、未生成新资产

---

## 一、问题背景

cue 是配乐**教学**站，示例音色的情感表现力是产品命脉。当前乐器试听有两条来路，各有死穴：

| 来路 | 资产 | 死穴 |
|---|---|---|
| Tone.js + GM SoundFont 单音 | `public/samples/<inst>/*.mp3` | **塑料 MIDI 味**：无揉弦、无运弓强弱、无乐句呼吸；humanize 只能减轻治不好。文档自评"FluidR3 GM 是 90 年代 MIDI 塑料味代名词" |
| MiniMax 整曲 demo | `public/samples/<inst>-real.mp3` | **控不住**：时长锁死、可能违背 prompt 加伴奏/人声 |

矛盾点：教学站讲"配乐如何揪心"，示例却是塑料音色，自打脸；但换 AI 整曲又控不住时长与编制。用户诉求收敛为四条同时满足：**有感情 + 短(15s)+ 时长可控 + 干净独奏**。

---

## 二、关键发现：`*-real.mp3` 的真实来历

排查 `public/samples/*-real.mp3`，证实**全部是 MiniMax 生成的 AI demo，不是真录音采样**：

- 9 个文件**时长完全一致 = 12.042449s** → AI 固定时长输出的指纹。
- 由 `scripts/gen-instrument-real-demos.py` 调 **MiniMax music-2.6**（早期 4 件 erhu/guzheng/guqin/choir 用 music-1.5）生成；2026-05-19 那次跑到第 5 件余额耗尽，9/21 件就位。
- 文件名 `-real` 是项目内"**真演奏 demo**"的叫法（相对 Tone.js 合成器），**不是"真录音"**，命名有误导。

关于"小提琴混人声合唱"：`violin` 的 prompt 明确写 *"Solo violin unaccompanied... Strictly no accompaniment, no piano, no orchestra, no other instruments"*，**意图是纯独奏、明令禁止合唱/乐团**。若实际听到合唱，即 **MiniMax music-2.6 无视了 solo 约束自行加料**——这与项目已记录的两条前科同源：

- "MiniMax 忽视 prompt 时长提示，输出 31–73s"（场景 MX 被迫硬截）；
- 脚本里反复堆 "no accompaniment / no other instruments"，正是因为 MiniMax 爱自作主张配伴奏。

**根因**：MiniMax music 没有强制时长、强制纯器乐的硬开关，全靠 prompt 暗示 + 抽卡。

---

## 三、ElevenLabs 调研

### 3.1 定价（2026-05，官方页）

**套餐（月费含额度）**

| 套餐 | 月费 | TTS 字符 | 音效次数 | 音乐分钟 |
|---|---|---|---|---|
| Free | $0 | 2 万 | 8 | 3 |
| Starter | $6 | 12 万 | 150 | 16 |
| Creator | $22（首月 $11）| 44 万 | 605 | 62 |
| Pro | $99 | 198 万 | 3000 | 304 |

**按量（PAYG，不订阅可用）**

- TTS Flash/Turbo：$0.05 / 千字符
- TTS Multilingual v2/v3：$0.10 / 千字符
- 音效 SFX：**$0.12 / 次**
- 音乐：**$0.3 / 分钟** → 15s ≈ **$0.075（¥0.5）/条**

### 3.2 Music API 能力（核心发现）

EL Music API 有两个 **MiniMax 没有的硬开关**，恰好打中 cue 的痛点：

| 参数 | 作用 | MiniMax 对应 |
|---|---|---|
| `music_length_ms`（3000–600000）| **硬控时长**，填 15000 即出 15s，不靠 prompt 暗示 | ✗ 忽视时长，吐 31–73s 要硬截 |
| `force_instrumental=true` | **保证无人声**（合唱属人声，直接砍掉）| ✗ 无此开关，故出现"小提琴混合唱" |
| `seed` | 满意的那条可复现 | ✗ |
| `model_id` | 当前 `music_v1` | — |

**残留风险**：API **无**硬参数强制"单一独奏乐器、零伴奏"，纯独奏仍靠 prompt 描述，遵守度不 100% 保证（EL/MiniMax 此点相同）。但 `force_instrumental` 已根除最刺耳的人声合唱，剩余顶多偶尔铺弦乐底，靠 `seed` + 听挑 + 重抽即可，成本极低。且时长已硬控 15s，**无需截断**，不会切坏乐句（优于 MiniMax 硬截）。

### 3.3 Sound Effects

`force` 文生音效，$0.12/次，可控时长（`duration_seconds`，可短至 0.5s）。**这是 MiniMax 完全没有的能力**——MiniMax 只有 TTS/music/Hailuo 视频/image。配乐课讲 *music vs sound design / spotting* 时需要的脚步/雨/刀剑等 diegetic 音效，只能走 EL。

### 3.4 TTS（结论：不引入）

旁白若要做，**MiniMax 已够且已接好**（`tts-minimax`，中文已验证，speech-2.6 有多音色 + 情感控制，换个亲切讲解音即可）。EL 中文虽自然，但对纯中文没好到值得新接 key + 多花钱。

---

## 四、Provider 选型结论（分工矩阵）

| 用途 | 选型 | 理由 |
|---|---|---|
| **乐器情感 demo（15s 独奏，替换现有 `*-real.mp3`）** | **EL Music** | `music_length_ms` 硬控 15s + `force_instrumental` 砍人声 + AI 真演奏有感情；SoundFont 太塑料、MiniMax 控不住 |
| **音效 SFX（spotting 教学内容轨）** | **EL SFX** | MiniMax 无此能力，唯一来源 |
| **场景拆解多轨同步 MX** | **维持 Tone.js** | AI 整曲控不住时间戳，五轨同处一条 wall-clock 才能 sample-accurate（既有结论，不变）|
| **乐句/单音教学（任意时长可复现）** | **维持 Tone.js + 采样** | 时长精确、可复现、零成本——适合"写谱"类示例，不适合"音色情感"类 |
| **整曲参考听感（不要求同步）** | MiniMax 或 EL 皆可 | 纯听、不对齐 |
| **旁白 TTS（若做）** | **MiniMax** | 已接好、中文验证、省一个 key |

**对前几轮结论的更正**：早先判断"音乐都走 MiniMax、EL 只配做 SFX"，在"有感情的短乐器示例"场景下**不成立**——EL Music 因 `music_length_ms` + `force_instrumental` 两个硬开关，在此场景反而是最优解。"AI 整曲控不住时长"是 **MiniMax 的毛病**，不应外推到 EL。

---

## 五、成本估算

替换全部 21 件乐器 demo（EL Music，15s/条）：

- PAYG：每件抽 2–3 条挑一条 ≈ 50 次生成 × $0.075 ≈ **$3.75（¥27）**
- 或订一个月 Starter（$6，含 16 min music ≈ 64 条 15s），跑完退订 ≈ **¥43**

对比现状：MiniMax 已花 ~¥5 出 9/21 件，仍卡余额、时长固定、可能混伴奏。**EL 路径又省又可控。**

SFX 内容轨（若做，100–200 条）：PAYG ¥85–170，或订一个月 Starter（150 次）出完退订 ≈ ¥43。

---

## 六、决策记录

| 日期 | 决策 | 依据 |
|---|---|---|
| 2026-05-20 | 乐器情感 demo 改用 EL Music，淘汰 MiniMax `*-real.mp3` | EL 有 `music_length_ms`+`force_instrumental`，MiniMax 两者皆无 |
| 2026-05-20 | TTS / 整曲参考 不引入 EL，维持 MiniMax | 中文 MiniMax 已够，不值新 key |
| 2026-05-20 | 多轨场景 MX、乐句单音 维持 Tone.js | sample-accurate 同步 + 任意时长可复现，AI 整曲做不到 |
| 2026-05-20 | SFX 教学内容轨锁定 EL（唯一来源） | MiniMax 无文生音效能力 |

---

## 七、下一步 / 待办

1. **接 EL key**，写 `~/claw/bin/sfx-elevenlabs` + `music-elevenlabs`（对齐现有 CLI：`--prompt` / `--out` / `--duration` / `--instrumental` / `--seed`）。
2. **A/B 验证**：出 1–2 条 violin / cello 的 15s `force_instrumental` 版，与仓库现有会混合唱的 MiniMax 版同台试听，确认情感与干净度差距值不值这几毛钱。
3. 验证通过后，批量替换 `gen-instrument-real-demos.py` 的后端，重出 21 件并落 `public/samples/<inst>-real.mp3`（保留文件名，仅换来源）。
4. （可选）若做 spotting 教学，规划一组 EL SFX diegetic 音效轨，叠进 SceneDetail 的 MultiTrackPlayer。

---

## 附：来源

- [ElevenLabs Music — Compose API](https://elevenlabs.io/docs/api-reference/music/compose)
- [Eleven Music API](https://elevenlabs.io/music-api)
- [Eleven Music capabilities](https://elevenlabs.io/docs/overview/capabilities/music)
- [ElevenLabs Pricing](https://elevenlabs.io/pricing) · [API Pricing](https://elevenlabs.io/pricing/api)
- 本地依据：`scripts/gen-instrument-real-demos.py`（violin prompt + solo 约束）、`docs/2026-05-19-Atlas-音质改造与套餐调研.md`（MiniMax 余额/时长前科）
