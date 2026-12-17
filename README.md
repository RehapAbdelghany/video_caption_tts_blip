# video_caption_tts_blip
Jupyter notebook that turns a video into captioned narration. It extracts frames, captions them with BLIP, merges repeated captions by semantic similarity, reads them aloud with gTTS (speeding up narration to fit each caption's time), and burns the captions and audio back onto the video.
