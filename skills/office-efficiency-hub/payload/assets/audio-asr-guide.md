# 会议录音转文字 · 引导与降级指南

本模板供「职场办公·效率枢纽」在用户上传会议录音、但环境无可用转写能力时，输出标准化的引导话术与安装指引。核心理念：**宁可不干活，也要给可落地的下一步**——绝不只回"我做不到"，也绝不伪造/猜测转写内容。

## 一、四级降级引导（标准提示话术）

> 检测到音频文件，但当前环境没有可用的转写能力（未启用第三方会议、未安装语音转文字技能、本机也未配置 ASR）。你可以任选一种方式继续：
> ① 最省事：用任意工具转成文字稿发我，我直接整理纪要；
> ② 开会用第三方会议 → 安装官方 `tencent-meeting-mcp` 并配置 Token，即可拉取云录制转写；
> ③ 想长期自动化 → 装一个语音转文字 skill，装好告诉我；
> ④ 数据要留本地 → 本机自托管 faster-whisper（我可给安装指引）。
> 选哪个？或直接把转写好的文字粘贴给我也行。

## 二、档位 1：粘贴文字稿（零门槛，推荐偶尔用）

用户用任意工具（第三方会议导出、飞书妙记、剪映字幕、手机自带转写等）把音频转成文字，直接发来。本技能走 §1 纪要提取。

## 三、档位 2：安装第三方会议官方 MCP Skill（tencent-meeting-mcp）

适用：经常用第三方会议开会，且会议已开启云录制。
- 安装官方 MCP Skill `tencent-meeting-mcp`（入口 `meeting.tencent.com/ai-skill.html`；SeaWork「技能」「连接器」菜单亦可装）。
- 在官网登录领取个人 Token，配置为环境变量 `TENCENT_MEETING_TOKEN`；**不要让用户在对话里粘贴 Token**。
- 装好后云录制自带转写，本技能经 `meeting-recap-tmeet` 拉取转写稿走 §1。
- 注意：旧文档写的 `tmeet` 连接器已不在官方接入路径上，**仅在连接器页点"信任"不会生效**；未配置时按档位 1/3/4 降级。

## 四、档位 3：安装语音转文字 skill

适用：想长期自动化、不愿手动转写。
- 在 SkillHub 安装任意「语音转文字 / 语音转写」类 skill。
- 装好后告诉本技能，后续音频直接分流调用它转写，再走 §1。

## 五、档位 4：本机自托管 faster-whisper（数据留本地，实测指引）

适用：数据敏感、不想出本机；或录音量大。

**本机实测环境（用户 2026-07 验证）**：
- 显卡 Intel Arc A770 16GB，但 faster-whisper 实际走 **CPU(int8)** 推理，非 XPU 加速。
- 模型 `small`：转写 14 分半音频约 **6–7 分钟**。
- 输出默认**繁体中文**，需 OpenCC `t2s` 转简体：`pip install opencc-python-reimplemented`（纯 Python 无原生依赖）。

**安装（国内镜像，避免官方源超时）**：
```bash
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple faster-whisper opencc-python-reimplemented
```

**调用（示例）**：
```python
from faster_whisper import WhisperModel
model = WhisperModel("small", device="cpu", compute_type="int8")
segments, _ = model.transcribe("会议录音.wav", language="zh", beam_size=5)
text = "\n".join(s.text for s in segments)
# 繁→简
from opencc import OpenCC
text = OpenCC("t2s").convert(text)
```

**提醒**：
- 少量录音够用；量大建议用档位 2/3（更快、带说话人分离）。
- 远场麦克风、重叠说话、电话窄带音(8kHz) 准确率会明显下降，转写后请人工核对关键数字与人名。

## 六、转写后纪要整理

无论哪档拿到文字稿，统一走 SKILL.md 分流表「会议纪要（任意来源）」→ dispatch.md §1，产出结构化纪要 + 行动项。转写稿标注 `[转写待核对]`，关键数字/人名提示用户核对。
