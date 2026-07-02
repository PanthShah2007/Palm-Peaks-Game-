# 🚙 Palm Peaks - AI Hand Gesture Hill Climbing Game

<p align="center">

<img src="https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5">
<img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3">
<img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript">
<img src="https://img.shields.io/badge/MediaPipe-Hand%20Tracking-34A853?style=for-the-badge">

</p>

<p align="center">
<b>Drive a hill-climbing truck using nothing but your hand gestures.</b><br>
An AI-powered browser game built with HTML5 Canvas and Google MediaPipe.
</p>

---

## 🌐 Live Demo

🎮 **Play Now**

https://panthshah2007.github.io/Palm-Peaks-Game-/

> **Note:** Allow camera permission when prompted to enjoy the full hand-gesture experience.

---

# 📖 About the Project

Palm Peaks is an innovative browser-based hill climbing game that replaces traditional keyboard controls with **real-time hand gesture recognition**.

Using your webcam and **Google MediaPipe Hand Tracking**, the game detects your hand movements and translates them into vehicle controls.

Raise your **open palm** to accelerate.

Close your **fist** to brake and reverse.

Your goal is to travel as far as possible while collecting coins, managing fuel, and avoiding flipping your vehicle over challenging terrain.

Everything runs directly in the browser without requiring any installation.

---

# ✨ Features

* 🖐️ AI-powered hand gesture controls
* 📷 Real-time webcam tracking
* 🚙 Physics-based hill climbing gameplay
* ⛰️ Infinite procedurally generated terrain
* 🪙 Coin collection system
* ⛽ Fuel management mechanics
* 📊 Live HUD displaying score, speed, distance, and fuel
* 🏆 High score saved using Local Storage
* 🎥 Live webcam preview
* ⚡ Smooth Canvas animations
* 💻 Responsive browser experience
* 🌐 Runs entirely inside the browser

---

# 🎮 Controls

| Hand Gesture        | Action         |
| ------------------- | -------------- |
| ✋ Open Palm         | Accelerate     |
| ✋ Raise Hand Higher | Increase Speed |
| ✊ Closed Fist       | Brake          |
| ✊ Hold Fist         | Reverse        |

---

# 🕹️ Gameplay

Your mission is simple but challenging.

* Drive as far as possible.
* Collect coins to increase your score.
* Pick up fuel cans before the tank runs empty.
* Reverse strategically on steep hills to gain momentum.
* Keep your vehicle balanced to avoid flipping.

The farther you travel, the higher your score.

---

# 🧠 How It Works

Palm Peaks uses **Google MediaPipe Hand Tracking** to detect your hand in real time through your webcam.

### 🚀 Acceleration

The game tracks the position of your wrist.

The higher your open palm appears inside the camera frame, the more throttle is applied.

Higher Hand = Faster Vehicle

---

### 🛑 Braking

When the fingers curl into a fist, the game recognizes the gesture and immediately activates braking.

Holding the fist allows the truck to reverse.

---

### 📷 Webcam Tracking

The live webcam feed continuously analyzes hand landmarks and updates the vehicle controls with very low latency.

---

# 🛠️ Built With

* HTML5
* CSS3
* JavaScript (ES6)
* HTML5 Canvas API
* Google MediaPipe
* MediaPipe Tasks Vision
* Local Storage API

---

# 📂 Project Structure

```
Palm-Peaks-Game/

│── index.html
│── README.md
```

---

# 🚀 Running Locally

Clone the repository

```bash
git clone https://github.com/PanthShah2007/Palm-Peaks-Game-.git
```

Open the project

```bash
cd Palm-Peaks-Game-
```

Run a local server

```bash
python -m http.server
```

Then visit

```
http://localhost:8000
```

Camera access requires **HTTPS** or **localhost**.

---


---

# 💡 Future Improvements

* 🔊 Background music
* 🎵 Sound effects
* 🚗 Multiple vehicles
* 🏔️ New maps and environments
* 🌙 Dynamic day/night cycle
* 🌧️ Weather effects
* 🏆 Achievements
* 🎮 Difficulty modes
* 👥 Multiplayer support
* 📱 Improved mobile compatibility
* 🎨 Enhanced animations and visual effects

---

# 🤝 Contributing

Contributions are welcome!

If you have ideas to improve gameplay, graphics, performance, or introduce new features, feel free to fork the repository and submit a pull request.

---

# 👨‍💻 Developer

**Panth Shah**

GitHub

https://github.com/PanthShah2007

LinkedIn

https://www.linkedin.com/in/panth-shah-445144389

---

# ⭐ Support

If you enjoyed this project,

⭐ Star the repository

🍴 Fork the project

💬 Share your feedback

Every star helps and is greatly appreciated!

---

# 📜 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and learn from the source code while providing appropriate attribution.
