# J. HAKIM AI VOICE

Personal browser-based audiobook maker. The source project is stored in [source/J_HAKIM_AI_VOICE_WEB.zip](source/J_HAKIM_AI_VOICE_WEB.zip). The deployment workflow extracts it, installs dependencies, builds the static site, and publishes the result to GitHub Pages.

## Publish

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **gh-pages** and **/(root)**, then save. If the branch is not listed yet, push a commit to `main` first and return after the Actions workflow finishes.
4. Open the Pages URL shown by GitHub.

## Features

- English US voices: Bella (female, default) and Michael (male).
- Import text-based PDF, DOCX, or TXT; or paste text.
- Automatically splits long books into parts and makes a separate MP3 for each part.
- Runs Kokoro TTS in the browser. It does not call a paid speech API.

## Important limitations

- First use downloads the Kokoro model (around 90–100 MB, may vary) and requires internet.
- Text-to-speech uses the phone or computer's memory and processor. The app has no fixed word cap, but no device can be guaranteed to handle every book size; very long books may fail or run slowly on a phone.
- The app creates separate MP3 part files, not one merged audiobook file.
- Scanned PDFs need OCR before importing.
- Keep the tab open while audio is being generated.
- Text and generated audio are processed in the browser; the model itself is downloaded from Hugging Face.

## Source

Download the project archive from the source folder above. Extract it and run:

```bash
npm install
npm run dev
```
