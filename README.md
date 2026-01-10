# TTS/VC 模型项目集合

本目录包含所有已部署的TTS（文本转语音）和VC（语音转换）模型项目。

## 目录结构

```
github/
├── GPT-SoVITS/          # GPT-SoVITS TTS和VC模型项目
├── SeedVC/              # SeedVC 语音转换模型项目
├── DiffVC/              # DiffVC 语音转换模型项目
├── E2-F5/               # E2/F5 TTS模型说明（通过pip包提供）
├── XTTS-Bark/           # XTTS/Bark TTS模型说明（通过pip包提供）
├── Vocus/               # Vocus TTS模型说明（API服务）
└── FishTTS/              # FishTTS模型说明（通过pip包提供）
```

## TTS模型（文本转语音）

### 1. GPT-SoVITS
- **类型**: 本地项目
- **位置**: `GPT-SoVITS/`
- **功能**: 高质量中文TTS，支持语音克隆
- **环境**: `GPTSoVits` conda环境
- **GitHub**: https://github.com/RVC-Boss/GPT-SoVITS

### 2. E2/F5
- **类型**: Python包 (`f5-tts`)
- **位置**: `E2-F5/README.md`
- **功能**: E2TTS和F5-TTS模型
- **环境**: `e2f5` conda环境
- **GitHub**: https://github.com/SWivid/F5-TTS

### 3. XTTS/Bark
- **类型**: Python包 (`TTS`)
- **位置**: `XTTS-Bark/README.md`
- **功能**: Coqui TTS的XTTS和Bark模型
- **环境**: `voicekit` conda环境
- **GitHub**: https://github.com/coqui-ai/TTS

### 4. Vocus
- **类型**: API服务
- **位置**: `Vocus/README.md`
- **功能**: 商业化TTS API，支持多语言
- **环境**: 无需本地环境
- **官网**: https://vocu.ai

### 5. FishTTS
- **类型**: Python包 (`fish_speech_lib`)
- **位置**: `FishTTS/README.md`
- **功能**: Fish Speech TTS模型
- **环境**: `fishspeech` conda环境
- **GitHub**: https://github.com/fishaudio/fish-speech

## VC模型（语音转换）

### 1. GPTSoVITS_VC
- **类型**: 本地项目（与GPT-SoVITS同一项目）
- **位置**: `GPT-SoVITS/`
- **功能**: GPT-SoVITS的语音转换功能
- **环境**: `GPTSoVits` conda环境

### 2. SeedVC
- **类型**: 本地项目
- **位置**: `SeedVC/`
- **功能**: SeedVC语音转换模型
- **环境**: `seedvc` conda环境
- **GitHub**: https://github.com/BenjaminShih/seed-vc

### 3. DiffVC
- **类型**: 本地项目
- **位置**: `DiffVC/`
- **功能**: DiffVC语音转换模型
- **环境**: `DiffVC` conda环境
- **GitHub**: https://github.com/cyrusyc/DiffVC

## 使用方式

所有模型都通过VoiceKit统一接口调用：

```python
from VoiceKit import AVAILABLE_TTS_MODELS, AVAILABLE_VC_MODELS

# TTS模型使用
tts_model = AVAILABLE_TTS_MODELS['模型名']
result = tts_model.infer(
    ref_audio="reference.wav",
    gen_text="要生成的文本",
    ref_text="参考文本"  # 部分模型需要
)

# VC模型使用
vc_model = AVAILABLE_VC_MODELS['模型名']
result = vc_model.infer(
    ref_audio="reference.wav",  # 目标音色
    target_audio="target.wav"   # 要转换的音频
)
```

## API服务

模型也可以通过HTTP API调用：

- **VoiceKit API**: `http://localhost:8000` (voicekit_api_bundle/server.py)
- **VoiceKit Complete API**: `http://localhost:28888` (czy/voicekit/api_complete.py)

## 模型统计

- **TTS模型总数**: 7个
  - 本地项目: 1个 (GPT-SoVITS)
  - Python包: 4个 (E2/F5, XTTS/Bark, FishTTS)
  - API服务: 1个 (Vocus)
  
- **VC模型总数**: 3个
  - 本地项目: 3个 (GPTSoVITS_VC, SeedVC, DiffVC)

## 注意事项

1. **GPT-SoVITS项目较大**（约121GB），复制可能需要较长时间
2. **Python包模型**需要先安装对应的pip包
3. **API服务模型**（Vocus）需要有效的API密钥
4. 每个模型都有对应的conda环境，使用前请激活相应环境

## 更新日期

最后更新: 2025年1月
