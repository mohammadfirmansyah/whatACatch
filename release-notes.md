# 🎯 What A Catch - v1.0.0

A fun and addictive ball-catching game built with React Native and Expo. This initial release delivers core gameplay mechanics, cross-platform support, and comprehensive documentation.

## ✨ What's New

- **Interactive Gameplay**: Click the randomly moving ball to score points
- **Score Tracking**: Real-time display showing hits out of total attempts
- **Win/Lose Mechanics**: Achieve 10 successful clicks (100% accuracy) to win
- **Cross-Platform Support**: Works seamlessly on iOS, Android, and Web
- **Responsive Design**: Adapts to different screen sizes and devices
- **Game Reset**: Play again functionality after game completion

## 🛠️ Technical Stack

- **React Native** - v0.81.5
- **React** - v19.1.0
- **Expo SDK** - v54.0.22
- **Expo Metro Runtime** - v6.1.2
- **Expo Status Bar** - v3.0.8

## 📚 Documentation

- **[README.md](README.md)** - Complete setup guide and game documentation
- **[CONTRIBUTING.md](CONTRIBUTING.md)** - Contribution guidelines and coding standards
- **[CHANGELOG.md](CHANGELOG.md)** - Detailed version history

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/mohammadfirmansyah/whatACatch.git
cd whatACatch

# Install dependencies
npm install

# Run the app
npm start
```

## 📦 What's Included

- ✅ Complete game source code with tutorial-style comments
- ✅ Cross-platform support (iOS, Android, Web)
- ✅ Responsive UI design
- ✅ Comprehensive documentation suite
- ✅ MIT License

## 🎮 Game Mechanics

- **Objective**: Click the blue ball 10 times
- **Attempts**: Exactly 10 attempts per game
- **Win Condition**: Score 10 points (100% accuracy required)
- **Ball Movement**: Random positioning within game boundaries
- **Score Display**: Real-time updates showing hits/attempts

## 📝 Key Features Explained

### Ball Positioning
```javascript
// Generate random position within game boundaries
const moveBall = () => {
  const top = Math.random() * (height * 0.4);
  const left = Math.random() * ((width * 0.9) - 25);
  setBallPosition({ top, left });
};
```

### Score Tracking
```javascript
const handleBallClick = () => {
  setAttempts(attempts + 1);
  setScore(score + 1);
  if(attempts == 9) {
    checkGameStatus();
  } else {
    moveBall();
  }
};
```

### Platform-Specific Alerts
- Native alerts on iOS/Android using `Alert.alert()`
- Browser alerts on Web using `window.alert()`
- Automatic platform detection with `Platform.OS`

## 🐛 Known Limitations

- No difficulty settings (ball speed, size)
- No sound effects or haptic feedback
- No high score persistence
- Fixed ball size and color
- Manual game reset only

## 🗺️ Roadmap

Planned for future releases:
- v1.1.0: Difficulty levels and ball speed variations
- v1.2.0: Sound effects and haptic feedback
- v1.3.0: High score tracking with AsyncStorage
- v1.4.0: Timer mode (30/60 second challenges)
- v1.5.0: Customizable themes and ball colors

## 📖 Learning Outcomes

Perfect for learning:
- React Native game development
- State management with hooks
- Cross-platform compatibility
- Responsive UI design
- Event handling and touch interactions
- Random positioning algorithms
- Platform-specific code execution

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Development setup instructions
- Coding standards and style guide
- Commit message conventions
- Pull request process

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

**Mohammad Firman Syah**
- GitHub: [@mohammadfirmansyah](https://github.com/mohammadfirmansyah)
- Repository: [whatACatch](https://github.com/mohammadfirmansyah/whatACatch)

---

**Note**: This is an initial release focused on core gameplay. For production use, consider adding features like sound effects, high score tracking, and difficulty levels.

Built with ❤️ using React Native & Expo
