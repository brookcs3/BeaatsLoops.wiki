This brief walkthrough explains the demo modal added to the frontend.
It plays the first uploaded track using the custom `AudioGraph` library when opened.

1. **HTML** – `frontend/index.html` now includes a button with ID `openModal` and a hidden modal element.
2. **Script** – `frontend/script.js` loads track data and defines `playDemo()`.
   When the modal opens, `playDemo()` creates an `AudioGraph` sampler to loop the first track.
3. **Styles** – The modal uses `.modal-backdrop` styles defined in `frontend/style.css` for a lightweight overlay.

Open `index.html` in a browser, upload a short audio clip, then click **Show Proof of Concept**. The modal appears and automatically loops the uploaded track, demonstrating interactive audio capabilities with Bun.