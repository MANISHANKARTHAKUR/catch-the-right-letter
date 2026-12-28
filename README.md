# catch-the-right-letter
A single-file, sound-first alphabet game for kids. Listen to the sound, tap the matching falling letter—no visual hints, pure auditory learning!

# 🎵 Sound & Letter — Catch the Right Alphabet

A simple, single-file browser game designed to help kids learn the English alphabet faster through **sound-first learning**. 

Instead of seeing which letter is the answer, kids **listen to the sound** and tap the matching falling letter. This turns learning into a fun "sound detective" challenge that builds **focus, curiosity, and letter recognition** from day one.

---

## 🌟 Why This Game Helps Kids Learn Faster

Most alphabet games show a letter and ask the child to click it—which quickly becomes visual matching or guessing. **Sound & Letter flips this around:**

- **Auditory Learning First:** Kids hear the letter sound and must find its shape. This strengthens the brain connection between **how a letter sounds** and **what it looks like**.
- **No Visual Hints:** There is no hint showing which falling letter is correct. The child has to listen carefully and think—building real recognition instead of rote clicking.
- **Curiosity & Focus:** Every round starts with a new sound. Kids naturally ask *"Which one is it?"*—turning study time into an exciting mini-mystery.
- **Instant Feedback:** Correct answers play a happy chime; wrong answers play a gentle alert buzz. Kids immediately learn from mistakes without frustration.
- **Adaptive Speed Levels:** Three modes let beginners start slow and gradually move to faster reflexes as their confidence grows.

---

## 🎮 How to Play

1. **Choose a Speed Mode** on the start screen:
   - 🌱 **Beginner** — Slow speed, 4 letters at a time, 5 lives (best for first-time learners)
   - ⚡ **Medium** — Medium speed, 6 letters at a time, 3 lives
   - 🔥 **Expert** — Fast speed, 8 letters at a time, 2 lives
2. **Listen** to the letter sound (spoken voice + unique musical tone).
3. **Tap the matching letter** before it falls off the screen.
4. **Correct tap** → Happy chime + Score up + Next sound plays.
5. **Wrong tap or missed letter** → Alert buzz + Lose a life ❤️.
6. Lose all lives → Choose a mode and play again right away!

---

## ✨ Key Features

- **100% Single File:** Everything is inside one `index.html` file. No folders, no downloads, no extra audio files needed.
- **Works on Mobile, Tablet & Laptop:** Touch-friendly controls for phones/tablets and mouse-friendly for computers.
- **Built-in Sound Engine:** Generates sounds directly in the browser using Web Audio API and Speech Synthesis. If a phone supports voice, it speaks the letter; otherwise, every letter has its own unique musical tone—so sound never fails.
- **No Visual Cheating:** The top badge/hint was removed on purpose so kids rely purely on hearing.
- **Smart Feedback Sounds:** Separate cheerful chime for correct taps and low alert buzz for wrong taps/misses.
- **Replay Sound Button:** Tap 🔊 replay anytime to hear the current target letter again.
- **Auto-Pause:** Game pauses automatically if the phone locks or the tab is switched.
- **High Score Saved:** Best score is saved in the browser automatically.

---

## 🚀 How to Run the Game

### Option 1: On Laptop / Computer
1. Save the game code as `index.html`.
2. Double-click the file to open it in Chrome, Edge, Firefox, or Safari.
3. Pick a mode and start playing!

### Option 2: On Mobile / Tablet
1. Host the `index.html` file on any free static host (like Netlify Drop, GitHub Pages, or Vercel).
2. Open the link in Chrome (Android) or Safari (iOS).
3. Tap a mode to start. 
4. *(Optional)* Tap browser menu → **"Add to Home Screen"** to use it fullscreen like an app.

---

## 👩‍🏫 Tips for Parents & Teachers

- **Start in Beginner Mode** and let the child listen calmly before tapping.
- Encourage the child to **say the letter out loud** after hearing the sound—this adds speaking practice.
- Use **Medium / Expert Mode** once the child recognizes letters quickly, to build processing speed and concentration.
- Keep sessions short (5–10 minutes) so curiosity stays high and learning stays fun!

---

## 🛠️ Technical Summary

- **HTML5 Canvas** for smooth falling letter animation
- **Web Audio API** for per-letter tones + correct/wrong feedback beeps
- **SpeechSynthesis API** for spoken letter pronunciation where supported
- **LocalStorage** for saving best score
- **Responsive, Touch-Optimized UI** with retina/high-DPI support
- **Zero External Dependencies** — works offline once saved

---

## 🎯 Goal

Make alphabet learning **playful, sound-driven, and curious**—so children don't just memorize letters, they *listen, think, and discover* them.
