# AI Content Generator - Presets Catalog

## Music Presets

### Available Music Presets

| Preset | BPM | Mood | Tags | Description |
|--------|-----|------|------|-------------|
| **jazz** | 95 | nostalgic | smooth, fusion, sophisticated | Smooth jazz fusion with walking bass, brushed drums, mellow saxophone |
| **blues** | 72 | soulful | delta, raw, authentic | Delta blues with guitar arpeggio, smooth bass, vintage amplifier warmth |
| **ethiopian-jazz** | 85 | mystical | ethio-jazz, modal, african | Ethiopian jazz fusion with Masenqo strings, Kirar patterns, Mulatu Astatke inspired |
| **cinematic** | 100 | epic | orchestral, film-score, triumphant | Epic orchestral with sweeping strings, powerful brass, Hans Zimmer inspired |
| **electronic** | 128 | euphoric | house, edm, festival | Progressive house with driving bass, synth arpeggios, festival anthem energy |
| **ambient** | 60 | peaceful | ambient, meditative, eno | Ambient soundscape with ethereal pads, reverb-drenched piano, Brian Eno inspired |
| **lofi** | 85 | relaxed | lofi, chill, study | Lo-fi hip-hop with vinyl crackle, dusty drum loops, mellow jazz samples |
| **rnb** | 90 | sultry | rnb, neo-soul, modern | Contemporary R&B with smooth synth pads, 808 bass, neo-soul chords |
| **salsa** | 180 | fiery | salsa, latin, cuban | Cuban salsa dura with tumbao piano, blazing trumpet, Fania Records inspired |
| **bachata** | 130 | romantic | bachata, latin, dominican | Dominican bachata romántica with requinto guitar, Romeo Santos inspired |
| **kizomba** | 95 | sensual | kizomba, zouk, african | Angolan kizomba with deep electronic bass, sensual groove, Lusophone African sound |

### How Presets Work

1. **Prompt Enhancement**: Presets provide detailed prompt templates that get combined with user input
2. **BPM Setting**: Automatic tempo setting based on genre conventions
3. **Style Consistency**: Pre-configured mood and tags ensure consistent output
4. **Token Efficiency**: Using presets reduces token usage compared to custom long prompts

### Adding New Presets

To add a new music preset:

1. **Create the preset** in `src/ai_content/presets/music.py`:
```python
INDILA_STYLE = MusicPreset(
    name="indila-style",
    prompt="""[French Romantic Pop]
[Melancholic Piano Melodies, Soft String Arrangements]
[Breathy Vocal Style, Emotional Delivery]
[Gentle Electronic Elements, Atmospheric Textures]
Indila 'Dernière Danse' inspired, romantic and haunting""",
    bpm=90,
    mood="melancholic",
    tags=["french", "romantic", "pop"],
)
```

2. **Add to registry**:
```python
MUSIC_PRESETS: dict[str, MusicPreset] = {
    preset.name: preset
    for preset in [
        # ... existing presets
        INDILA_STYLE,
    ]
}
```

3. **Usage**:
```bash
uv run ai-content music -p "love song" --style indila-style --provider lyria
```

## Video Presets

### Available Video Presets

| Preset | Aspect Ratio | Duration | Style Keywords | Description |
|--------|--------------|----------|----------------|-------------|
| **nature** | 16:9 | 5s | documentary, wildlife, golden-hour | Majestic lion in savanna grass, cinematic slow motion, nature documentary style |
| **urban** | 21:9 | 5s | cyberpunk, urban, neon | Neon-lit Tokyo streets at night, rain reflecting lights, Blade Runner inspired |
| **space** | 16:9 | 5s | sci-fi, space, contemplative | Astronaut in space station, Earth through window, Interstellar inspired |
| **abstract** | 1:1 | 5s | abstract, commercial, satisfying | Flowing liquid metal morphing through geometric shapes, iridescent reflections |
| **ocean** | 16:9 | 5s | ocean, underwater, paradise | Crystal clear turquoise waves, underwater camera, bioluminescent particles |
| **fantasy** | 21:9 | 5s | fantasy, epic, dragon | Ancient dragon soaring over misty mountains, Lord of the Rings inspired |

### Video Preset Features

1. **Aspect Ratio Control**: Pre-configured ratios for different platforms (16:9, 21:9, 1:1)
2. **Duration Optimization**: Recommended lengths for each style
3. **Cinematic Descriptions**: Detailed scene descriptions with camera techniques
4. **Style Consistency**: Keywords ensure visual coherence

### Adding New Video Presets

To add a new video preset:

1. **Create the preset** in `src/ai_content/presets/video.py`:
```python
ROMANTIC = VideoPreset(
    name="romantic",
    prompt="""Candlelit dinner table with rose petals softly falling,
gentle focus pull between two lovers' hands touching,
warm golden hour lighting through window,
slow motion romantic gesture, soft bokeh background,
4K cinematic, emotional and intimate""",
    aspect_ratio="16:9",
    duration=5,
    style_keywords=["romantic", "intimate", "golden-hour"],
)
```

2. **Add to registry** (similar to music presets)

## Preset Usage Examples

### Music Generation
```bash
# Using preset
uv run ai-content music --style bachata --provider lyria --duration 20

# Custom prompt with preset enhancement
uv run ai-content music -p "french love song" --style cinematic --provider lyria
```

### Video Generation
```bash
# Using preset
uv run ai-content video --style nature --provider veo --duration 5

# Custom prompt with preset
uv run ai-content video -p "mountain sunset" --style fantasy --provider veo
```

## Best Practices

1. **Start with Presets**: Use existing presets to understand style capabilities
2. **Combine with Custom Prompts**: Use presets as base and add specific details
3. **Match BPM to Mood**: Different genres have conventional tempos
4. **Consider Aspect Ratios**: Choose video ratios based on target platform
5. **Token Conservation**: Presets are more token-efficient than long custom prompts

## Preset Customization

- **Modify Existing**: Edit prompt text in preset definitions
- **Create Genre Variants**: Add sub-genres (e.g., "smooth-jazz", "acid-jazz")
- **Platform Optimization**: Create presets optimized for specific aspect ratios
- **Cultural Styles**: Add presets for specific cultural music styles</content>
<parameter name="filePath">c:\Users\yohan\OneDrive\Desktop\tenx\Task2\trp1-ai-artist\exploration\PRESETS.md