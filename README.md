# Video Captioning and Text-to-Speech Narration

An AI-powered video processing project that automatically generates natural-language descriptions for sampled video frames, converts those descriptions into spoken narration, and produces a captioned video with synchronized audio.

This project was completed as a task assigned by **Omar Gira**.

## Project Overview

The system transforms a video into an accessible, narrated version through the following pipeline:

1. **Video input:** Upload a video in Google Colab or provide a local file path.
2. **Frame extraction:** Use OpenCV to sample frames at a configurable time interval.
3. **Image captioning:** Apply the pretrained BLIP image-captioning model to generate a textual description for each sampled frame.
4. **Caption grouping:** Merge consecutive captions that describe similar content. The notebook includes character-based similarity and semantic similarity using sentence embeddings.
5. **Text-to-speech:** Convert each caption into English speech using gTTS.
6. **Audio timing:** Adjust narration speed when a clip is longer than its assigned segment, then place each clip at the corresponding timestamp.
7. **Video captioning:** Draw the generated captions onto the original video frames.
8. **Final rendering:** Combine the captioned video with the generated narration using FFmpeg.

## Models and Technologies

### BLIP — Image Captioning

The project uses `Salesforce/blip-image-captioning-base` through Hugging Face Transformers.

BLIP (Bootstrapping Language-Image Pre-training) is a vision-language model. In this image-captioning setup, the image is processed by a vision encoder and a text decoder generates a natural-language description conditioned on the visual representation.

**Role in this project:** Understand sampled video frames and generate descriptive text for them.

### TTS — Text-to-Speech

The project uses **gTTS (Google Text-to-Speech)** to convert the generated English captions into speech.

**Role in this project:** Turn each caption into a narration clip. The clips are then aligned with their corresponding video segments. FFmpeg is used to adjust playback speed when needed.

> Note: gTTS is the text-to-speech library/service used in this implementation; the notebook does not implement or train a TTS neural-network architecture itself.

### Semantic Similarity

The notebook also uses `all-MiniLM-L6-v2` from Sentence Transformers to create sentence embeddings and compare captions using cosine similarity. This helps group consecutive frames with semantically similar descriptions, even when their wording is not identical.

## Architecture / Workflow

```text
                Input Video
                     |
                     v
          Frame Extraction (OpenCV)
                     |
                     v
             Sampled Video Frames
                     |
                     v
           BLIP Image Captioning
          (Vision Encoder + Decoder)
                     |
                     v
             Frame Descriptions
                     |
                     v
          Caption Similarity Grouping
        (Sentence Embeddings + Cosine
                 Similarity)
                     |
                     v
              Caption Segments
                 /       \
                /         \
               v           v
        Caption Overlay   gTTS Text-to-Speech
          (OpenCV)             |
                               v
                       Audio Clips / Timing
                         (pydub + FFmpeg)
                \              /
                 \            /
                  v          v
                 Final Video
          (Captions + Narration Audio)
```

## Requirements

The notebook installs its main Python dependencies in the first cells:

- Python
- PyTorch
- Transformers
- Pillow
- OpenCV
- Sentence Transformers
- gTTS
- pydub
- pandas
- FFmpeg

## How to Run

### Option 1: Google Colab

1. Open the notebook in Google Colab.
2. Run the installation cell.
3. Upload a video when prompted.
4. Run the notebook cells in order.
5. Preview the generated video and narration.
6. Download `final_output.mp4` from the final cell.

### Option 2: Local Environment

1. Clone or download this repository.
2. Install the required dependencies.
3. Make sure FFmpeg is installed and available on your system PATH.
4. Open the notebook in Jupyter Notebook or JupyterLab.
5. Run the cells in order and provide the path to your input video when prompted.

## Configuration

The notebook provides configurable settings:

| Parameter | Default | Description |
|---|---:|---|
| `FRAME_INTERVAL_SEC` | `2.0` | Time interval, in seconds, between sampled frames. |
| `SEMANTIC_THRESHOLD` | `0.6` | Cosine-similarity threshold used to merge consecutive captions. |
| `MAX_TTS_SPEEDUP` | `2.0` | Maximum narration speed-up factor. |
| `CAPTION_WRAP` | `45` | Approximate maximum characters per displayed caption line. |

Increasing the semantic similarity threshold makes caption merging more restrictive; decreasing it can merge more captions.

## Output

The main output is:

- **`final_output.mp4`** — the original video with generated captions overlaid and AI-generated narration mixed into its audio track.

Intermediate files include extracted frames, individual narration clips, a narration audio track, and a captioned silent video.

## Key Learning Outcomes

- Explored a vision-language image-captioning workflow using BLIP.
- Learned how BLIP combines visual encoding and language generation for image captioning.
- Applied a pretrained model to sampled video frames.
- Used sentence embeddings and cosine similarity to group semantically similar captions.
- Built a text-to-speech narration pipeline with gTTS.
- Worked with audio duration, playback-speed adjustment, and timeline alignment.
- Used OpenCV and FFmpeg to render and combine video, captions, and audio.

## Repository Contents

- `video_caption_tts_blip.ipynb` — the complete implementation notebook.
- `README.md` — project documentation.
- `final_output.mp4` — include the generated demo video in the repository if you want it available as a preview/download.

## Acknowledgment

Task assigned by **Omar Gira**.
