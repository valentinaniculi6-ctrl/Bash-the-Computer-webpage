# Bash the Computer (2004) – Web Edition

A minimalist web wrapper to play the classic 2004 Flash game **Bash the Computer** (*Metele al Ordenata*) directly in your browser without Flash Player, powered by [Ruffle](https://ruffle.rs).

👉 **[PLAY NOW ONLINE](https://github.io)**

---

## 🖱️ Controls

| Action | Input |
| :--- | :--- |
| **Punch / Smash PC parts** | Left Click |

---

## 💻 How to Run Locally
Because modern browsers block local `.swf` files when opened directly via `file://`, you need a local web server to run it offline:

1. Clone this repository or download the latest `.zip` from the [Releases](../../releases) page.
2. Open a terminal inside the project folder and start a local server:
   * **Python:**
     ```bash
     python -m http.server 8000
     ```
   * **Node.js:**
     ```bash
     npx serve
     ```
   * **VS Code:** Open the folder and click **Go Live** (using the *Live Server* extension).
3. Open `http://localhost:8000` in your browser and click **PLAY**.
