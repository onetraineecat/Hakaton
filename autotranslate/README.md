# Video Translation Tool

A Python tool that translates videos by extracting audio, transcribing speech, translating the text, and generating new audio in the target language.

## Features

- 🌐 **Web Interface** - Easy-to-use Streamlit web panel
- 🎥 Extracts audio from video files
- 🎤 Transcribes speech using OpenAI Whisper
- 🌍 Translates text using Google Translate
- 🔊 Generates natural-sounding speech using Microsoft Edge TTS
- 🎬 Combines translated audio with original video
- 📊 Real-time progress tracking
- 👁️ Preview videos before and after translation

## Prerequisites

1. **Python 3.8+** installed
2. **FFmpeg** installed (required for video processing)

### Installing FFmpeg

- **macOS**: `brew install ffmpeg`
- **Ubuntu/Debian**: `sudo apt-get install ffmpeg`
- **Windows**: Download from [ffmpeg.org](https://ffmpeg.org/download.html)

## Installation

1. Clone or download this repository

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. The first time you run the script, Whisper will download the model automatically (this may take a few minutes).

## Usage

### 🌐 Web Interface (Recommended)

The easiest way to use the tool is through the web interface:

1. Start the web server:
```bash
streamlit run app.py
```

2. Open your browser to the URL shown (usually `http://localhost:8501`)

3. In the web interface:
   - Load the Whisper model using the button in the sidebar
   - Upload your video file
   - Select the target language
   - Click "Translate Video"
   - Download your translated video when processing is complete

The web interface provides:
- ✅ Easy video upload with drag-and-drop
- ✅ Real-time progress tracking
- ✅ Preview of original and translated videos
- ✅ View transcription and translation
- ✅ One-click download

### 💻 Command Line Interface

For command-line usage:

```bash
python autotranslate.py input_video.mp4 -l es -o output_spanish.mp4
```

#### Arguments

- `input`: Path to input video file (required)
- `-l, --language`: Target language code (required)
  - Examples: `es` (Spanish), `fr` (French), `de` (German), `ja` (Japanese), `zh` (Chinese), etc.
- `-o, --output`: Path to output video file (optional)
  - If not specified, output will be named: `input_filename_translated_language.ext`

#### Examples

```bash
# Translate to Spanish
python autotranslate.py video.mp4 -l es -o video_spanish.mp4

# Translate to French (auto-generated output name)
python autotranslate.py video.mp4 -l fr

# Translate to Japanese
python autotranslate.py clip.mov -l ja -o clip_japanese.mov
```

## Supported Languages

The tool supports all languages available in Google Translate and Microsoft Edge TTS, including:

- English (en)
- Spanish (es)
- French (fr)
- German (de)
- Italian (it)
- Portuguese (pt)
- Russian (ru)
- Japanese (ja)
- Korean (ko)
- Chinese (zh)
- Arabic (ar)
- Hindi (hi)
- And many more...

Use standard two-letter language codes (ISO 639-1).

## How It Works

1. **Audio Extraction**: Extracts audio track from the input video
2. **Transcription**: Uses Whisper AI to convert speech to text
3. **Translation**: Translates the transcribed text to the target language
4. **Text-to-Speech**: Generates new audio using Edge TTS
5. **Video Assembly**: Combines the new audio with the original video

## Notes

- Processing time depends on video length and your system's capabilities
- The first run may take longer as Whisper downloads the model
- Large videos will take more time to process
- Audio quality and pronunciation depend on the TTS service

## Troubleshooting

### FFmpeg not found
- Make sure FFmpeg is installed and in your system PATH
- Verify with: `ffmpeg -version`

### Model download issues
- Whisper models are downloaded automatically on first use
- Ensure you have internet connection and sufficient disk space (~150MB for base model)

### Memory issues with large videos
- Try processing shorter segments
- Use a smaller Whisper model by modifying the code (change `"base"` to `"tiny"` or `"small"`)

## License

This project is open source and available for personal and educational use.

