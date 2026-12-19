LOVE LETTER PORTRAIT — UPDATED PROJECT

Files:
- index.html: complete app (52 translations, dense photo-matched word portrait, subtle camera story, press-and-hold 4x close-up, language glow, background removal, guided tour and 1080x1920 video export)
- package.json: local preview command

Run locally:
1. Open this project folder in VS Code.
2. Open Terminal in that folder.
3. Run: npm start
4. Open: http://localhost:5173

You can also publish the folder directly on Netlify because index.html is at the project root and there is no build step.

How to use:
- Upload the clearest, highest-resolution photo you have.
- The whole photo is fitted into the frame without cropping. A dense micro-text grid samples the photo so facial details stay recognizable.
- Keep the cursor over the portrait to reveal colour.
- Press and hold the LEFT mouse button on a word to smoothly zoom in up to 4x. While still holding, move the pointer to pan the close-up. Release the button to smoothly zoom back out. The close-up never stays active after release.
- The automatic camera stays almost fully zoomed out, with only occasional, very subtle movement toward different parts of the photo.

Notes:
- Background removal downloads MediaPipe Selfie Segmentation from jsDelivr, so it needs an internet connection.
- Background music: use “Choose music” to select an MP3, WAV, M4A or other browser-supported audio file. Press “Play music” to preview it on the website, and use the volume slider to adjust it.
- Video export mixes the selected music into the 1080 x 1920 recording. The track starts at the beginning, loops if needed, and fades out near the end. If no music file is selected, the export will be silent.
- The browser chooses the supported video format; Chrome commonly exports WebM, while some browsers support MP4.
