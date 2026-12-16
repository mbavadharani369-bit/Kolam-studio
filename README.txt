KOLAM STUDIO — LOCAL WEB APP

What it does
- Adjust dot rows and columns (3–17 each)
- Change dot spacing, size, and shape
- Draw with finger or mouse; erase; undo and redo
- Optional mirrored drawing
- Load starter Lotus, Loops, and Star patterns
- Save designs in this browser on this device
- Download the current design as a PNG
- Works without an internet connection; no account or external libraries

RUN ON A COMPUTER
1. Extract the kolam-studio folder.
2. Open Terminal / Command Prompt inside the kolam-studio folder.
3. Run: python -m http.server 8000
4. Open: http://localhost:8000
5. To stop the server, press Ctrl+C in the terminal.

RUN ON ANDROID
Option A: Open index.html directly from a file manager or a code editor that has a Preview option.
Option B (with Termux installed):
1. Put this folder in a location Termux can access.
2. In Termux, go to the folder containing index.html.
3. Run: python -m http.server 8000
4. Open http://127.0.0.1:8000 in your phone browser.

NOTES
- Saved designs live in this browser's local storage. Clearing browser data may remove them.
- PNG export downloads an image of the canvas.
- This is a static, local-first app; it does not need a backend server or internet access.

QUICK START ON WINDOWS
- Double-click start-server.bat, then visit http://localhost:8000

QUICK START ON MAC / LINUX
- Open a terminal in this folder and run: ./start-server.sh
- Visit http://localhost:8000
