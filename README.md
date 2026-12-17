#Video Captioning with BLIP and TTS

This notebook takes a video and produces a new version with on-screen captions and spoken narration.

Pipeline:

Upload a video (Colab or local path).
Extract frames at a fixed interval.
Caption each frame with BLIP (Salesforce/blip-image-captioning-base).
Merge consecutive frames with the same meaning using sentence embeddings (all-MiniLM-L6-v2), so a repeated caption is shown once for its whole duration.
Generate speech for each caption with gTTS, and speed it up with ffmpeg when it's longer than its time slot.
Draw captions onto the frames and mix the narration into the audio track, then export final_output.mp4.

Requirements: Python 3, ffmpeg, and internet access for the model downloads and gTTS. A GPU is optional.

Usage: Open video_caption_tts.ipynb in Google Colab (or run it locally) and run all cells. Adjust FRAME_INTERVAL_SEC, SEMANTIC_THRESHOLD, and MAX_TTS_SPEEDUP at the top to tune the output.

Known limitations: BLIP captions are short and generic. Narration is capped at a 2x speed-up, so long captions may be cut off.
