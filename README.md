#  Video Dubbing Notebook

This notebook provides a step-by-step guide to automatically **dub a video** using:
-  **AssemblyAI** — for transcription and speaker diarization  
-  **ElevenLabs** — for text-to-speech (TTS) dubbing  

The workflow extracts audio from a video, identifies speakers, generates dubbed voices for each speaker, and merges the new audio back into the original video — all automatically.

##  Setup
1. Install dependencies:
   ```bash
   pip install moviepy assemblyai elevenlabs pydub
