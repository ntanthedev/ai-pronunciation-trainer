# CLAUDE.md - AI Assistant Guide for AI Pronunciation Trainer

> **Last Updated:** 2025-11-14
> **Repository:** AI Pronunciation Trainer
> **Primary Language:** Python 3.x
> **Framework:** Flask + Vanilla JavaScript

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Architecture & Design](#architecture--design)
4. [Key Components](#key-components)
5. [Development Workflows](#development-workflows)
6. [Code Conventions](#code-conventions)
7. [Testing Guidelines](#testing-guidelines)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Purpose
AI Pronunciation Trainer is a web application that provides objective, automated feedback on pronunciation quality using AI-powered speech recognition and phonetic analysis. Users can practice pronunciation in multiple languages and receive real-time accuracy scores.

### Tech Stack
- **Backend:** Python 3.x, Flask
- **Frontend:** Vanilla JavaScript, Bootstrap 5.1.3
- **ML/AI:** PyTorch, Hugging Face Transformers (Whisper), Silero Models
- **Speech Processing:** torchaudio, audioread, soundfile
- **Phoneme Conversion:** Epitran (German), eng_to_ipa (English)
- **Alignment:** Dynamic Time Warping (dtwalign)

### Supported Languages
- **German (de):** Default language
- **English (en):** Secondary language

### Live Demo
- **URL:** https://aipronunciationtr.com
- **Supported Browser:** Chrome (desktop) recommended

---

## Repository Structure

```
ai-pronunciation-trainer/
├── webApp.py                    # Flask app entry point (runs on :3000)
├── pronunciationTrainer.py      # Core pronunciation evaluation engine
├── models.py                    # Model factory functions (ASR, TTS)
├── ModelInterfaces.py          # Abstract interfaces (IASRModel, ITTSModel, etc.)
├── AIModels.py                 # Neural network model implementations
├── RuleBasedModels.py          # Phoneme conversion models (Epitran wrappers)
├── whisper_wrapper.py          # OpenAI Whisper ASR wrapper
├── WordMatching.py             # DTW-based word alignment
├── WordMetrics.py              # Levenshtein edit distance calculation
├── utilsFileIO.py              # File I/O utilities
├── lambdaSpeechToScore.py      # Lambda handler for speech scoring
├── lambdaTTS.py                # Lambda handler for text-to-speech
├── lambdaGetSample.py          # Lambda handler for sample retrieval
├── unitTests.py                # Unit test suite
├── requirements.txt            # Python dependencies
├── data_de_en_2.pickle        # Cached phoneme data (optimization)
│
├── databases/
│   ├── data_de.csv            # German sentence database (~5K sentences)
│   └── data_en.csv            # English sentence database (~5K sentences)
│
├── static/
│   ├── css/
│   │   └── style-new.css      # Custom responsive styling
│   ├── javascript/
│   │   └── callbacks.js       # Frontend application logic (19.8 KB)
│   ├── ASR_good.wav           # High score feedback sound
│   ├── ASR_okay.wav           # Medium score feedback sound
│   └── ASR_bad.wav            # Low score feedback sound
│
└── templates/
    └── main.html              # Main UI template (Bootstrap-based)
```

### File Statistics
- **Total Python Lines:** 1,215
- **Python Files:** 14
- **Frontend Files:** 2 (JS + CSS)
- **Test Cases:** 8 across 3 test classes

---

## Architecture & Design

### Application Flow

```
User Records Audio
        ↓
Frontend (callbacks.js)
        ↓ POST /GetAccuracyFromRecordedAudio
Flask Server (webApp.py)
        ↓
lambdaSpeechToScore.py
        ↓
PronunciationTrainer.processAudioForGivenText()
        ├── Preprocess Audio (normalize, resample)
        ├── ASR Model (Whisper) → Transcription
        ├── Phoneme Converter (Epitran/eng_to_ipa) → IPA
        ├── Word Matching (DTW) → Alignment
        └── Word Metrics (Edit Distance) → Accuracy Score
        ↓
Return JSON (score, IPA, per-word accuracy, timing)
        ↓
Frontend Updates UI (color-coded results)
```

### Design Patterns

1. **Factory Pattern**
   - `getTrainer(language)` - Creates language-specific trainers
   - `getASRModel(language)` - Creates appropriate ASR models
   - `getTTSModel(language)` - Creates TTS models

2. **Interface/Protocol Pattern**
   - Abstract base classes: `IASRModel`, `ITextToSpeechModel`, `ITextToPhonemModel`
   - Multiple implementations: Neural (Silero), Transformer (Whisper), Rule-based (Epitran)

3. **Pipeline Pattern**
   - `PronunciationTrainer.processAudioForGivenText()` orchestrates sequential processing
   - Each step depends on the previous: Audio → Transcription → Phonemes → Alignment → Metrics

4. **Lambda Handler Pattern**
   - AWS Lambda-compatible handlers: `lambda_handler(event, context)`
   - Used for serverless deployment compatibility

5. **Adapter Pattern**
   - `WhisperASRModel` wraps HuggingFace Transformers pipeline
   - `EpitranPhonemConverter` wraps Epitran library

### Key Algorithms

**1. Pronunciation Accuracy Calculation**
```python
# File: pronunciationTrainer.py:159-197
1. Convert reference text to phonemes (IPA)
2. Convert transcribed text to phonemes (IPA)
3. Align words using DTW
4. Calculate Levenshtein distance per word
5. Accuracy = (total_phonemes - mismatches) / total_phonemes * 100
```

**2. Word Alignment (DTW)**
```python
# File: WordMatching.py
1. Build distance matrix using edit_distance
2. Apply Dynamic Time Warping (dtwalign library)
3. Map reference words to transcribed words
4. Handle missing/extra words gracefully
```

**3. Audio Preprocessing**
```python
# File: pronunciationTrainer.py:67-75
1. Resample from 48kHz to 16kHz (if needed)
2. Subtract mean (center around zero)
3. Scale amplitude by factor of 3
4. Return normalized float32 array
```

---

## Key Components

### 1. Flask Routes (webApp.py)

| Route | Method | Purpose | Input | Output |
|-------|--------|---------|-------|--------|
| `/` | GET | Serve main UI | - | HTML template |
| `/getAudioFromText` | POST | Generate reference audio | `{text, language}` | Base64 WAV |
| `/getSample` | POST | Get practice sentence | `{category, language}` | `{sentence, ipa, translation}` |
| `/GetAccuracyFromRecordedAudio` | POST | Evaluate pronunciation | `{text, recordedAudio, language}` | `{accuracy, ipa, categories, corrections}` |

**Run Server:**
```bash
python webApp.py
# Runs on http://127.0.0.1:3000
```

### 2. ASR Models (models.py, whisper_wrapper.py)

**Default: OpenAI Whisper**
```python
# File: whisper_wrapper.py
model = pipeline(
    "automatic-speech-recognition",
    model="openai/whisper-base",
    return_timestamps="word"
)
```

**Fallback: Silero STT**
```python
# File: models.py:19-38
model, decoder, utils = torch.hub.load(
    repo_or_dir='snakers4/silero-models',
    model='silero_stt',
    language=language
)
```

**When to use which:**
- **Whisper (default):** Faster, more accurate, better word-level timestamps
- **Silero:** Fallback if Whisper unavailable, still very capable

### 3. Phoneme Converters (RuleBasedModels.py)

**German:**
```python
class EpitranPhonemConverter(ITextToPhonemModel):
    def __init__(self):
        self.backend = epitran.Epitran('deu-Latn')
```

**English:**
```python
class EngPhonemConverter(ITextToPhonemModel):
    def convertToPhonem(self, text):
        ipa = eng_to_ipa.convert(text)
        # Clean up: remove *, replace ˈ with '
```

### 4. Database Structure (databases/)

**CSV Format:**
```csv
sentence
Hallo, wie geht es dir?
Das ist ein einfacher Satz.
...
```

**Difficulty Categories (lambdaGetSample.py:42-60):**
- **Category 0 (Random):** All sentences (0-100+ words)
- **Category 1 (Easy):** 1-8 words
- **Category 2 (Medium):** 9-20 words
- **Category 3 (Hard):** 21+ words

**Score Multipliers:**
- Easy: 1.0x
- Medium: 1.3x
- Hard: 1.6x
- Random: 1.3x

### 5. Frontend Logic (callbacks.js)

**Global State:**
```javascript
var AILanguage = "de";           // Current language
var currentSample = "";          // Current practice sentence
var currentScore = 0;            // Cumulative score
var sample_difficult = 2;        // Difficulty level (0-3)
var scoreMultiplier = 1.3;       // Score multiplier
var isRecording = false;         // Recording state
var serverWorking = false;       // Server busy state
```

**Key Functions:**
- `startMediaDevice()` - Initialize microphone (48kHz)
- `recordSample()` / `stopRecording()` - Audio capture
- `getNextSample()` - Fetch practice sentence
- `playAudio()` - Play reference audio (TTS)
- `mediaRecorder.onstop` - Submit for evaluation
- `generateWordModal()` - Display per-word results

**API Calls:**
```javascript
// Fetch sample
fetch('/getSample', {
    method: 'POST',
    body: JSON.stringify({category, language})
})

// Evaluate pronunciation
fetch('/GetAccuracyFromRecordedAudio', {
    method: 'POST',
    body: JSON.stringify({text, recordedAudio, language})
})
```

---

## Development Workflows

### Local Development Setup

1. **Clone Repository**
   ```bash
   git clone <repo-url>
   cd ai-pronunciation-trainer
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Install ffmpeg**
   - **Windows:** Download from https://ffmpeg.org/download.html, add to PATH
   - **macOS:** `brew install ffmpeg`
   - **Linux:** `apt-get install ffmpeg`

4. **Run Application**
   ```bash
   python webApp.py
   ```
   Navigate to http://127.0.0.1:3000

5. **Run Tests**
   ```bash
   python -m unittest unitTests
   ```

### Adding a New Language

Follow these steps to add support for a new language:

#### Backend Changes

1. **Add Language Identifier** (lambdaGetSample.py)
   ```python
   # Add to dataset initialization
   self.datasets['fr'] = pd.read_csv('./databases/data_fr.csv', sep=';')
   ```

2. **Create Database File** (databases/data_fr.csv)
   ```csv
   sentence
   Bonjour, comment allez-vous?
   ...
   ```

3. **Add Phoneme Model** (RuleBasedModels.py)
   ```python
   class FrenchPhonemConverter(ITextToPhonemModel):
       def __init__(self):
           self.backend = epitran.Epitran('fra-Latn')

       def convertToPhonem(self, text):
           return self.backend.transliterate(text)
   ```

4. **Register Trainer** (lambdaSpeechToScore.py)
   ```python
   # Add at module level
   trainer_fr = getTrainer('fr')
   ```

5. **Update Factory Function** (pronunciationTrainer.py)
   ```python
   def getTrainer(language: str):
       if language == 'fr':
           return PronunciationTrainer(
               getASRModel('fr'),
               FrenchPhonemConverter()
           )
   ```

#### Frontend Changes

6. **Add Language Case** (callbacks.js)
   ```javascript
   function changeLanguage() {
       if (selectedLanguage == 'French') {
           AILanguage = "fr";
           changeVoice('Pierre'); // French voice
       }
   }
   ```

7. **Update HTML** (main.html)
   ```html
   <select id="languageBox">
       <option onclick="changeLanguage()">German</option>
       <option onclick="changeLanguage()">English</option>
       <option onclick="changeLanguage()">French</option>
   </select>
   ```

#### Verification

8. **Verify Whisper Support**
   - Check: https://github.com/openai/whisper#available-models-and-languages
   - If not supported, implement custom ASR in `models.getASRModel()`

9. **Test End-to-End**
   ```bash
   python -m unittest unitTests.TestPhonemConverter.test_french
   ```

---

## Code Conventions

### Python Style

**Naming Conventions:**
- **Classes:** PascalCase (`PronunciationTrainer`, `IASRModel`)
- **Functions:** camelCase (`getTrainer`, `processAudioForGivenText`)
- **Variables:** snake_case (`sample_rate`, `word_locations`)
- **Constants:** UPPER_SNAKE_CASE (not heavily used)

**File Organization:**
```python
# 1. Standard library imports
import os
import tempfile

# 2. Third-party imports
import torch
import numpy as np
from flask import Flask

# 3. Local imports
from models import getASRModel
from ModelInterfaces import IASRModel
```

**Interface Pattern:**
```python
# File: ModelInterfaces.py
class IASRModel:
    def processAudio(self, audio):
        raise NotImplementedError

    def getTranscript(self) -> str:
        raise NotImplementedError
```

**Type Hints:**
```python
# Use type hints for function signatures
def getTrainer(language: str) -> PronunciationTrainer:
    pass

def edit_distance_python(seq1: str, seq2: str) -> float:
    pass
```

### JavaScript Style

**Naming Conventions:**
- **Variables:** camelCase (`currentSample`, `isRecording`)
- **Functions:** camelCase (`startMediaDevice`, `playAudio`)
- **Constants:** UPPER_SNAKE_CASE (rarely used)

**Async Patterns:**
```javascript
// Use fetch API with async/await or .then()
fetch('/getSample', {
    method: 'POST',
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(data => {
    // Handle response
})
.catch(error => {
    UIError();
});
```

**State Management:**
```javascript
// Use global variables for app state
var AILanguage = "de";
var isRecording = false;

// Block UI during server operations
function blockUI() {
    serverWorking = true;
    // Disable controls
}
```

### Audio Conventions

**Sample Rates:**
- **Frontend Recording:** 48kHz (browser default)
- **Backend Processing:** 16kHz (resampled for models)
- **Model Output:** 16kHz

**Audio Formats:**
- **Frontend → Backend:** Base64-encoded OGG
- **Backend → Frontend:** Base64-encoded WAV
- **Internal Processing:** float32 NumPy arrays

**Normalization:**
```python
# File: pronunciationTrainer.py:67-75
audio = audio - np.mean(audio)  # Center around zero
audio = audio * 3                # Amplify by factor of 3
```

### Error Handling

**Backend:**
```python
# Use try-except for external API calls
try:
    transcript = self.asr_model.getTranscript()
except Exception as e:
    print(f"ASR Error: {e}")
    return default_response
```

**Frontend:**
```javascript
// Use UIError() for user-facing errors
function UIError() {
    document.getElementById("accuracy-text").innerHTML =
        "Hmm, there's an error. Try recording again!";
}
```

---

## Testing Guidelines

### Unit Tests (unitTests.py)

**Test Classes:**

1. **TestDataset** - Validates sentence database sampling
   ```python
   def test_easy_sentences(self):
       # Category 1: 0-8 words
       self.test_category(1, 0, 8)
   ```

2. **TestPhonemConverter** - Validates IPA conversion
   ```python
   def test_english(self):
       converter = EngPhonemConverter()
       result = converter.convertToPhonem("Hello, this is a test")
       self.assertEqual(result, "hɛˈloʊ, ðɪs ɪz ə tɛst")
   ```

3. **TestScore** - Validates accuracy calculation
   ```python
   def test_exact_transcription(self):
       # Perfect match should be 100%
       trainer = getTrainer('en')
       result = trainer.processAudioForGivenText(
           reference_text="hello",
           audio=recording_of_hello
       )
       self.assertEqual(result['accuracy'], 100)
   ```

**Run Tests:**
```bash
# All tests
python -m unittest unitTests

# Specific test class
python -m unittest unitTests.TestScore

# Specific test method
python -m unittest unitTests.TestScore.test_exact_transcription
```

### Manual Testing Checklist

When making changes, verify:

- [ ] Audio recording starts/stops correctly
- [ ] Reference audio (TTS) plays properly
- [ ] Accuracy score displays (0-100%)
- [ ] Per-word results show color coding (green/orange/red)
- [ ] IPA notation displays correctly
- [ ] Language switching works (German ↔ English)
- [ ] Difficulty categories return appropriate sentences
- [ ] Score multipliers apply correctly
- [ ] UI blocks during server processing
- [ ] Error states display user-friendly messages

### Performance Benchmarks

**Expected Latency:**
- **Sample Retrieval:** <100ms
- **TTS Generation:** 1-2 seconds
- **ASR Transcription:** 2-3 seconds (Whisper)
- **Full Evaluation:** 3-5 seconds total

**Model Loading Times (first run):**
- **Whisper:** ~5-10 seconds
- **Silero TTS:** ~3-5 seconds
- **Epitran:** <1 second

---

## Common Tasks

### Task 1: Fix a Bug in Accuracy Calculation

**Location:** `pronunciationTrainer.py:159-197`

**Example: Accuracy always returns 0%**

1. **Add Debug Logging:**
   ```python
   def getPronunciationAccuracy(self, real_transcription,
                                  reference_transcription):
       print(f"Reference: {reference_transcription}")
       print(f"Transcribed: {real_transcription}")

       reference_phonemes = self.phonem_model.convertToPhonem(
           reference_transcription
       )
       transcribed_phonemes = self.phonem_model.convertToPhonem(
           real_transcription
       )

       print(f"Reference IPA: {reference_phonemes}")
       print(f"Transcribed IPA: {transcribed_phonemes}")
   ```

2. **Check Word Matching:**
   ```python
   mapped_words = self.matchSampleAndRecordedWords(...)
   print(f"Mapped words: {mapped_words}")
   ```

3. **Verify Edit Distance:**
   ```python
   for ref, trans in mapped_words:
       distance = edit_distance_python(ref_ipa, trans_ipa)
       print(f"{ref} vs {trans}: distance={distance}")
   ```

4. **Run Unit Test:**
   ```bash
   python -m unittest unitTests.TestScore.test_exact_transcription
   ```

### Task 2: Add a New Feature (Pitch Analysis)

**Goal:** Display pitch (frequency) alongside accuracy

1. **Backend: Add Pitch Extraction** (pronunciationTrainer.py)
   ```python
   def getWordsPitch(self, audio, word_locations):
       """Extract pitch using librosa or torchaudio"""
       import librosa
       pitches = []
       for start, end in word_locations:
           segment = audio[start:end]
           f0 = librosa.yin(segment, sr=16000, fmin=80, fmax=400)
           pitches.append(float(np.mean(f0)))
       return pitches
   ```

2. **Include in Response** (lambdaSpeechToScore.py)
   ```python
   result = trainer.processAudioForGivenText(...)
   pitches = trainer.getWordsPitch(audio, word_locations)

   return {
       **result,
       'pitches': pitches
   }
   ```

3. **Frontend: Display Pitch** (callbacks.js)
   ```javascript
   mediaRecorder.onstop = async () => {
       const response = await fetch('/GetAccuracyFromRecordedAudio', ...);
       const data = await response.json();

       // Display pitch for each word
       data.pitches.forEach((pitch, i) => {
           console.log(`Word ${i}: ${pitch.toFixed(1)} Hz`);
       });
   }
   ```

4. **UI Update** (main.html)
   ```html
   <div id="pitch-display">
       Average pitch: <span id="pitch-value">--</span> Hz
   </div>
   ```

5. **Test:**
   - Record audio with varying pitch
   - Verify pitch values are reasonable (80-400 Hz)
   - Check UI updates correctly

### Task 3: Improve Error Handling

**Problem:** Generic "Hmm, there's an error" message

**Solution: Add specific error types**

1. **Backend: Return Error Codes** (lambdaSpeechToScore.py)
   ```python
   try:
       result = trainer.processAudioForGivenText(...)
       return result
   except AudioDecodingError:
       return {'error': 'AUDIO_DECODE_FAILED'}
   except ASRModelError:
       return {'error': 'ASR_FAILED'}
   except Exception as e:
       print(f"Unexpected error: {e}")
       return {'error': 'UNKNOWN'}
   ```

2. **Frontend: Handle Specific Errors** (callbacks.js)
   ```javascript
   .then(data => {
       if (data.error) {
           switch(data.error) {
               case 'AUDIO_DECODE_FAILED':
                   alert('Could not process audio. Try again.');
                   break;
               case 'ASR_FAILED':
                   alert('Speech recognition failed. Speak more clearly.');
                   break;
               default:
                   UIError();
           }
       } else {
           // Process successful result
       }
   })
   ```

---

## Troubleshooting

### Common Issues

#### Issue 1: "ffmpeg not found" Error

**Symptoms:**
```
FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'
```

**Solution:**
```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt-get install ffmpeg

# Windows
# Download from https://ffmpeg.org/download.html
# Add bin/ folder to PATH environment variable
```

**Verification:**
```bash
ffmpeg -version
```

#### Issue 2: Whisper Model Fails to Load

**Symptoms:**
```
OSError: Can't load model openai/whisper-base
```

**Solution:**
```python
# File: whisper_wrapper.py
# Try smaller model
model = pipeline(
    "automatic-speech-recognition",
    model="openai/whisper-tiny",  # Changed from whisper-base
    return_timestamps="word"
)
```

**Alternative:** Fallback to Silero
```python
# File: models.py
# Change default in getASRModel()
def getASRModel(language: str, use_whisper: bool = False):  # Changed to False
```

#### Issue 3: CORS Error in Browser Console

**Symptoms:**
```
Access to fetch at 'http://127.0.0.1:3000/getSample' from origin
'http://localhost:3000' has been blocked by CORS policy
```

**Solution:**
Already handled in `webApp.py`:
```python
from flask_cors import CORS
CORS(app)
```

**If still failing:**
```python
# More permissive CORS
CORS(app, resources={r"/*": {"origins": "*"}})
```

#### Issue 4: Audio Recording Not Working

**Symptoms:**
- Microphone permission denied
- No audio captured

**Solution:**
1. **Check Browser Permissions:** Chrome → Settings → Privacy → Microphone
2. **Use HTTPS:** `getUserMedia()` requires secure context
3. **Check Console:**
   ```javascript
   navigator.mediaDevices.getUserMedia({audio: true})
       .then(stream => console.log('Mic access granted'))
       .catch(error => console.error('Mic error:', error));
   ```

#### Issue 5: Low Accuracy Scores Even for Good Pronunciation

**Symptoms:**
- Accuracy consistently <50% for known-good audio

**Diagnosis:**
```python
# File: pronunciationTrainer.py
# Add logging in processAudioForGivenText()
print(f"Expected: {text}")
print(f"Transcribed: {transcript}")
```

**Common Causes:**
1. **Audio Quality:** Background noise, low volume
2. **Language Mismatch:** Wrong language selected
3. **Phoneme Model Issues:** Check IPA conversion
4. **Word Alignment:** DTW failing to match words

**Fix: Adjust Preprocessing**
```python
# File: pronunciationTrainer.py:67-75
# Reduce amplification if clipping
audio = audio * 2  # Changed from 3
```

#### Issue 6: Windows File Permission Error

**Symptoms:**
```
PermissionError: [WinError 32] The process cannot access the file
because it is being used by another process
```

**Solution (Already Fixed in Commit 060b32c):**
```python
# File: lambdaSpeechToScore.py
# Use context manager for tempfile
with tempfile.NamedTemporaryFile(delete=False, suffix='.ogg') as f:
    f.write(audio_bytes)
    temp_path = f.name

# Process file
audio, sr = audioread_load(temp_path, sr=16000)

# Clean up
os.unlink(temp_path)
```

---

## Git Workflow

### Branch Strategy

**Current Branch:**
- `claude/claude-md-mhz27kq6cpjd4l47-01Qkid6jxt7nHSCd2kTvhGFj`

**Main Branch:**
- `main` (or `master`)

**Feature Development:**
1. Create feature branch: `git checkout -b feature/new-language-support`
2. Develop and test
3. Commit with descriptive messages
4. Push: `git push -u origin feature/new-language-support`
5. Create pull request to `main`

### Commit Message Conventions

**Format:**
```
<type>: <subject>

<body (optional)>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `refactor:` - Code restructuring
- `test:` - Add or update tests
- `docs:` - Documentation changes
- `chore:` - Maintenance tasks

**Examples:**
```
feat: Add French language support

- Added French phoneme converter
- Created data_fr.csv database
- Updated frontend language selector

fix: Resolve Windows file permission error in tempfile handling

- Use context manager for tempfile
- Explicitly delete file after processing
- Fixes issue #22

refactor: Replace OR-Tools with DTW for faster alignment

- Removed OR-Tools dependency
- Implemented dtwalign for word matching
- ~10x speedup in alignment step
```

### Recent Development History

| Commit | Description | Impact |
|--------|-------------|--------|
| `a82ceeb` | Merge fix for Windows file permission error | Stability |
| `060b32c` | Fix: Resolve file permission in tempfile | Windows compatibility |
| `e254695` | Merge Whisper wrapper improvements | Accuracy |
| `cef24f7` | Removed OR-Tools, added DTW | Performance (10x) |
| `c540b7b` | Added Whisper as default STT | Accuracy improvement |
| `328ddfc` | Made text-to-read editable | UX enhancement |

---

## Performance Optimization

### Model Caching

**Pre-initialize models** (lambdaSpeechToScore.py):
```python
# Load at module level (singleton)
trainer_SST_lambda = getTrainer('de')
trainer_SST_lambda_en = getTrainer('en')

def lambda_handler(event, context):
    # Reuse cached trainer
    trainer = trainer_SST_lambda if language == 'de' else trainer_SST_lambda_en
```

### Pickle Caching

**Cache phoneme conversions:**
```python
# File: data_de_en_2.pickle
# Stores pre-computed phoneme mappings
# Reduces initialization time from ~30s to <1s
```

### Audio Resampling

**Use torchaudio for fast resampling:**
```python
# File: lambdaSpeechToScore.py:64-67
resampler = torchaudio.transforms.Resample(orig_freq=sr, new_freq=16000)
audio = resampler(torch.tensor(audio).float())
```

### Frontend Optimization

**Disable UI during processing:**
```javascript
function blockUI() {
    serverWorking = true;
    document.getElementById("record-button").disabled = true;
    // Prevents duplicate requests
}
```

---

## Security Considerations

### Input Validation

**Backend:**
```python
# Validate language parameter
ALLOWED_LANGUAGES = ['de', 'en']
if language not in ALLOWED_LANGUAGES:
    return {'error': 'Invalid language'}
```

**Frontend:**
```javascript
// Sanitize text input
const sanitizedText = text.replace(/<script>/gi, '');
```

### File Handling

**Use temporary files safely:**
```python
# Always use context managers
with tempfile.NamedTemporaryFile(delete=False) as f:
    # Process
    pass
os.unlink(temp_path)  # Clean up
```

### CORS Configuration

**Currently permissive (development):**
```python
CORS(app)  # Allows all origins
```

**Production recommendation:**
```python
CORS(app, resources={
    r"/*": {"origins": ["https://aipronunciationtr.com"]}
})
```

---

## Deployment

### Local Deployment
```bash
python webApp.py
# Access at http://127.0.0.1:3000
```

### AWS Lambda Deployment

**Lambda Handlers Ready:**
- `lambdaSpeechToScore.lambda_handler`
- `lambdaTTS.lambda_handler`
- `lambdaGetSample.lambda_handler`

**Deployment Steps:**
1. Package dependencies: `pip install -r requirements.txt -t package/`
2. Add code files to package
3. Create deployment zip: `cd package && zip -r ../deployment.zip .`
4. Upload to Lambda (with layers for large dependencies)
5. Configure API Gateway routes
6. Set memory to 3GB+ (for models)
7. Set timeout to 60s+

### Production Considerations

**Model Hosting:**
- Consider using SageMaker endpoints for model inference
- Reduces Lambda cold start time
- Better scalability

**Database:**
- Move CSV to S3 or DynamoDB
- Faster loading, better scalability

**Caching:**
- Use CloudFront for static assets
- Redis for session management

---

## Resources

### Documentation
- **Whisper:** https://github.com/openai/whisper
- **Epitran:** https://github.com/dmort27/epitran
- **eng_to_ipa:** https://github.com/mphilli/English-to-IPA
- **dtwalign:** https://github.com/titu1994/dtwalign
- **Flask:** https://flask.palletsprojects.com/

### Model Cards
- **Whisper Base:** https://huggingface.co/openai/whisper-base
- **Silero Models:** https://github.com/snakers4/silero-models

### Research Papers
- **Whisper:** Radford et al., "Robust Speech Recognition via Large-Scale Weak Supervision"
- **DTW:** Sakoe & Chiba, "Dynamic programming algorithm optimization for spoken word recognition"

---

## FAQ for AI Assistants

**Q: Should I use Whisper or Silero for ASR?**
A: Use Whisper (default). It's faster and more accurate with better word-level timestamps.

**Q: How do I handle a new language request?**
A: Follow the "Adding a New Language" workflow. Ensure Whisper supports it and find an appropriate IPA converter.

**Q: Can I modify the accuracy calculation algorithm?**
A: Yes, but maintain backward compatibility. The algorithm is in `pronunciationTrainer.py:159-197`. Consider adding a parameter for algorithm selection.

**Q: Why is there both `lambdaSpeechToScore.py` and `pronunciationTrainer.py`?**
A: Separation of concerns. `lambdaSpeechToScore.py` handles HTTP/Lambda interface, `pronunciationTrainer.py` contains core logic. This allows reuse in different contexts.

**Q: How do I debug phoneme conversion issues?**
A: Add logging in `RuleBasedModels.py`, run unit tests, verify IPA output matches expected. Check Epitran documentation for language-specific quirks.

**Q: Can I replace DTW with a different alignment algorithm?**
A: Yes. Implement in `WordMatching.py:get_best_mapped_words()`. Ensure it returns the same format: `[(ref_word, trans_word), ...]`

**Q: How do I optimize for mobile browsers?**
A: Use smaller Whisper model (`whisper-tiny`), reduce audio quality (8kHz), implement client-side compression, add progressive loading.

---

## Contact & Contribution

**Issues:** Report bugs and request features via GitHub Issues
**Pull Requests:** Welcome! Follow existing code style and add unit tests
**License:** Apache License 2.0

---

**End of CLAUDE.md**

> This guide is maintained for AI assistants working with this codebase. Keep it updated as the project evolves.
