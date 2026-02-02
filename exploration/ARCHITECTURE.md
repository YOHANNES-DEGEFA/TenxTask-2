# AI Content Generator - Architecture Exploration

## Package Structure Analysis

### Main Modules in `src/ai_content/`

The codebase is organized into the following main modules:

#### 1. `core/` - Foundation Layer
- **`provider.py`**: Abstract base classes for different provider types (MusicProvider, VideoProvider, ImageProvider)
- **`registry.py`**: Singleton registry system for dynamic provider discovery and instantiation using decorator-based registration
- **`result.py`**: Data structures for generation results and metadata
- **`exceptions.py`**: Custom exception hierarchy for provider errors
- **`job_tracker.py`**: SQLite-based persistence for tracking generation jobs and preventing duplicates

#### 2. `providers/` - Provider Implementations
Organized by vendor/platform:
- **`google/`**: Google AI services
  - `lyria.py`: Real-time music generation (streaming WebSocket)
  - `veo.py`: Video generation
  - `imagen.py`: Image generation
- **`aimlapi/`**: AIMLAPI platform services
  - `minimax.py`: Music generation with vocals support
  - `client.py`: Shared API client
- **`kling/`**: KlingAI direct API services

#### 3. `pipelines/` - Orchestration Workflows
- **`base.py`**: Base pipeline classes
- **`music.py`**: Music generation pipeline
- **`video.py`**: Video generation pipeline
- **`full.py`**: Complete content creation workflows

#### 4. `presets/` - Style Templates
- **`music.py`**: Pre-configured music style presets (jazz, blues, cinematic, etc.)
- **`video.py`**: Video style presets with aspect ratios

#### 5. `config/` - Configuration Management
- **`settings.py`**: Pydantic-based configuration with environment variable support
- **`loader.py`**: Configuration loading logic

#### 6. `integrations/` - External Services
- **`media.py`**: Media processing utilities
- **`archive.py`**: Internet Archive integration
- **`youtube.py`**: YouTube upload functionality

#### 7. `utils/` - Utilities
- **`file_handlers.py`**: File I/O operations
- **`lyrics_parser.py`**: Lyrics file parsing
- **`retry.py`**: Retry logic with exponential backoff

#### 8. `cli/` - Command Line Interface
- **`main.py`**: Typer-based CLI with Rich formatting

### Key Architectural Patterns

1. **Plugin Architecture**: Providers register themselves using decorators, enabling extensibility without core modifications
2. **Registry Pattern**: Singleton registry for provider discovery and lazy instantiation
3. **Abstract Base Classes**: Provider interfaces ensure consistent APIs across different vendors
4. **Configuration as Code**: Pydantic models for type-safe configuration
5. **Result Objects**: Structured return values with metadata and error handling
6. **Job Tracking**: SQLite persistence prevents duplicate generations and tracks costs

### Data Flow

```
CLI Command → Registry → Provider Instance → API Call → Result Object → File Output
     ↓                                                            ↓
  Presets Applied                                            Job Tracked
  Config Loaded                                              Metadata Stored
```

### Dependencies

- **Core**: `httpx`, `pydantic`, `pyyaml`
- **CLI**: `typer`, `rich`
- **Google**: `google-genai`, `google-api-python-client`
- **Media**: `pillow`, `moviepy`
- **Persistence**: SQLite (built-in)
- **Async**: Native asyncio support</content>
<parameter name="filePath">c:\Users\yohan\OneDrive\Desktop\tenx\Task2\trp1-ai-artist\exploration\ARCHITECTURE.md