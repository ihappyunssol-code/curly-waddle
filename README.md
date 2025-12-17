# How to Preview This Website

This project is a static site (HTML/CSS/JS). You need a local server to view it correctly in Chrome.

## Option A: VS Code Live Server (Recommended)
1. Install the **Live Server** extension in VS Code (ID: `ritwickdey.LiveServer`).
2. Open `index.html` in the editor.
3. Click **"Go Live"** at the bottom right of VS Code status bar.
   *(Or right-click inside `index.html` and select "Open with Live Server")*
4. Chrome will open automatically at `http://127.0.0.1:5500`.

## Option B: Built-in Python Server
If you have Python installed (available on most developer machines):
1. Open a terminal in this folder.
2. Run:
   ```bash
   python -m http.server 5500
   ```
3. Open your browser to: [http://localhost:5500](http://localhost:5500)

## Option C: Node.js (npx)
If you have Node.js installed:
1. Open a terminal.
2. Run:
   ```bash
   npx serve .
   ```
3. Open the URL shown in the terminal (usually port 3000, but you can configure it).
