# 📚 Peblo AI Story Buddy

A Flutter application developed for the **Peblo Flutter Developer Intern Challenge**.

The app delivers a fun and interactive storytelling experience for children through text-to-speech narration, an AI buddy character, and a data-driven quiz system.

---

## 🎯 Challenge Objective

Build a single-screen mobile application that:

- Narrates a story using Text-to-Speech (TTS)
- Reveals a quiz after narration completion
- Uses JSON-driven quiz rendering
- Provides child-friendly interactions and animations
- Handles success and failure states gracefully

---

## ✨ Features

### 🤖 AI Story Buddy (Raga)
- Friendly mascot character
- Child-focused visual design
- Happy success state after correct answers

### 🔊 Text-to-Speech Narration
- Story narration using Flutter TTS
- Audio state management
- Smooth playback experience

### 📖 Story Experience
- Story card displaying the narration content
- Interactive storytelling flow
- Kid-friendly UI

### 🧠 Data-Driven Quiz Engine
Quiz is generated from JSON data:

```json
{
  "question": "What colour was Pip the Robot's lost gear?",
  "options": ["Red", "Green", "Blue", "Yellow"],
  "answer": "Blue"
}
```

Supports:
- Dynamic question rendering
- Variable number of options
- Future backend integration

### ❌ Wrong Answer Feedback
- Shake animation
- Haptic feedback
- Retry support

### 🎉 Success Celebration
- Confetti animation
- Success card
- Happy Raga mascot state
- Positive reinforcement

---

## 🛠 Tech Stack

- Flutter
- Dart
- Riverpod
- Flutter TTS
- Google Fonts
- Confetti Package

---

## 📂 Project Structure

```text
lib/
│
├── constants/
├── models/
├── providers/
├── screens/
├── services/
├── widgets/
└── main.dart
```

---

## 🔄 App Flow

1. Launch application
2. View Raga AI Buddy
3. Read story content
4. Tap "Read Me A Story"
5. Listen to narration
6. Quiz appears automatically
7. Answer the question
8. Receive feedback
9. Celebrate success 🎉

---

## 🚀 Performance Considerations

- Lightweight Flutter implementation
- Riverpod state management
- Minimal rebuilds
- Smooth animations
- Designed for mid-range Android devices

---

## 📱 Screens Included

- Story Screen
- AI Buddy Section
- Story Card
- Quiz Card
- Success Celebration State

---

## 👨‍💻 Developer

**Pratyksh Somani**

Flutter Developer Intern Assessment Submission for Peblo.

---

## 📹 Demo

The demonstration video showcases:

- Story narration
- Quiz interaction
- Wrong answer handling
- Success celebration
- Overall user experience
