# ✂️ Rock Paper Scissors - Computer Vision Game

An interactive, real-time **Rock Paper Scissors** game powered by Computer Vision and Hand Tracking. Play against an AI opponent using your webcam and physical hand gestures!

---

## 🌟 Features

* **Real-time Hand Tracking:** Detects hand gestures instantly using OpenCV and `cvzone`.
* **AI Opponent:** Randomly generates AI moves (Rock, Paper, or Scissors).
* **Automated Score Board:** Tracks scores for both the Player and the AI across rounds.
* **Graphical UI:** Overlays webcam feed, timer, score, and move results on a custom background template.

---

## 🎮 How to Play & Gestures

1. Run the Python script.
2. Press the **`s`** key on your keyboard to start a 3-second countdown.
3. Show your hand gesture to the webcam before the timer hits zero:

| Move | Gesture | Finger Combination |
| :--- | :--- | :--- |
| **Rock** ✊ | Fist | All fingers down (`[0, 0, 0, 0, 0]`) |
| **Paper** ✋ | Open Palm | All fingers up (`[1, 1, 1, 1, 1]`) |
| **Scissors** ✌️ | Peace Sign | Index & Middle fingers up (`[0, 1, 1, 0, 0]`) |

---

## 📁 Project Directory Structure

Before running the code, ensure your project folder is organized as follows:

```text
├── Images/
│   ├── BG.png           # Background graphic layout (1280x720)
│   ├── Rock.png         # AI Rock image overlay
│   ├── Paper.png        # AI Paper image overlay
│   └── Scissor.png      # AI Scissors image overlay
├── main.py              # Main Python script
├── requirements.txt     # Dependency list
└── README.md            # Project documentation
