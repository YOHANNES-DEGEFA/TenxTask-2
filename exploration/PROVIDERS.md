# AI Content Generator - Provider Capabilities

## Available Providers

### Music Providers

#### 1. Google Lyria (`lyria`)
- **Type**: Real-time streaming music generation
- **API**: WebSocket-based streaming
- **Features**:
  - Instrumental only (no vocals)
  - 48kHz, 16-bit, stereo output
  - BPM and temperature control
  - Weighted prompt system
  - Realtime streaming (no waiting for completion)
- **Limitations**:
  - No vocal/lyric support
  - Experimental API (may change)
- **Use Cases**: Background music, instrumentals, ambient tracks

#### 2. AIMLAPI MiniMax (`minimax`)
- **Type**: Music generation with vocals
- **API**: REST-based generation
- **Features**:
  - Vocal synthesis with lyrics
  - Reference audio for style transfer
  - Multiple vocal styles
  - Song structure support
- **Limitations**:
  - Requires AIMLAPI account/key
  - Non-realtime (async generation)
- **Use Cases**: Songs with vocals, lyrics-based music

### Video Providers

#### 3. Google Veo (`veo`)
- **Type**: AI video generation
- **API**: Google GenAI
- **Features**:
  - Text-to-video
  - Image-to-video support
  - Multiple aspect ratios
  - High-quality output
- **Use Cases**: Short video clips, animations, visual storytelling

### Image Providers

#### 4. Google Imagen (`imagen`)
- **Type**: AI image generation
- **API**: Google GenAI
- **Features**:
  - Text-to-image
  - High-resolution output
  - Style control
- **Use Cases**: Album art, thumbnails, visual assets

### Provider Comparison

| Provider | Type | Vocals | Realtime | API Key Required | Cost Estimate |
|----------|------|--------|----------|------------------|---------------|
| Lyria | Music | ❌ | ✅ | Google Gemini | Low |
| MiniMax | Music | ✅ | ❌ | AIMLAPI | Medium |
| Veo | Video | N/A | ❌ | Google Gemini | High |
| Imagen | Image | N/A | ❌ | Google Gemini | Low |

### Key Differences

1. **Lyria vs MiniMax**:
   - Lyria: Fast, streaming, instrumental-only
   - MiniMax: Slower, async, supports vocals/lyrics

2. **Google vs AIMLAPI**:
   - Google: Single API key for all services
   - AIMLAPI: Separate platform, different pricing

3. **Realtime vs Async**:
   - Realtime (Lyria): Immediate streaming, lower latency
   - Async (MiniMax, Veo): Queue-based, higher quality potential

### Provider Selection Guide

- **For background music**: Use Lyria (fast, cheap, instrumental)
- **For songs with vocals**: Use MiniMax (requires AIMLAPI key)
- **For video content**: Use Veo (Google Gemini key required)
- **For images**: Use Imagen (Google Gemini key required)

### Configuration Requirements

```env
# Google Gemini (required for Lyria, Veo, Imagen)
GEMINI_API_KEY=your_google_api_key

# AIMLAPI (optional, for MiniMax vocals)
AIMLAPI_KEY=your_aimlapi_key

# KlingAI (not used in current setup)
KLINGAI_API_KEY=your_kling_key
KLINGAI_SECRET_KEY=your_kling_secret
```

### Error Handling

- **AuthenticationError**: Invalid or missing API key
- **ProviderError**: Provider-specific issues (rate limits, service unavailable)
- **GenerationError**: Content generation failures
- **Network errors**: Connection issues with external APIs

### Best Practices

1. **Start with Lyria**: Fast feedback, low cost
2. **Use presets**: Pre-configured styles reduce token usage
3. **Test with short durations**: 15-20 seconds for experimentation
4. **Monitor API quotas**: Different providers have different limits
5. **Handle failures gracefully**: Network issues are common with AI APIs</content>
<parameter name="filePath">c:\Users\yohan\OneDrive\Desktop\tenx\Task2\trp1-ai-artist\exploration\PROVIDERS.md