# Changelog

All notable changes to What A Catch will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-05

### ✨ Added

- **Core Gameplay**
  - Interactive ball-catching game mechanic
  - Random ball positioning within game boundaries
  - Click/touch detection on moving ball
  - Score tracking system (hits out of total attempts)
  - Win condition: 10 successful clicks required
  - Lose condition: Less than 10 successful clicks
  - Game reset functionality for replay

- **User Interface**
  - Clean and minimal UI design
  - Real-time score display showing "Score: X / Y"
  - Instructional text: "Click the ball 10 times to win!"
  - Yellow game area (90% width, 80% height)
  - Blue ball (25x25 pixels) with smooth positioning
  - Responsive layout adapting to different screen sizes

- **Cross-Platform Support**
  - iOS support via Expo
  - Android support via Expo
  - Web support via Expo Web
  - Platform-specific alert dialogs (native vs browser)

- **Technical Features**
  - React Native 0.81.5 integration
  - Expo SDK 54.0.22 configuration
  - State management with React hooks (useState, useEffect)
  - Dimensions API for responsive design
  - Platform detection for cross-platform compatibility

- **Documentation**
  - Comprehensive README.md with setup instructions
  - CONTRIBUTING.md with development guidelines
  - MIT License
  - Game rules and mechanics documentation

### 🛠️ Technical Details

- **Framework**: React Native 0.81.5
- **Platform**: Expo SDK 54.0.22
- **React Version**: 19.1.0
- **Target Platforms**: iOS, Android, Web
- **Game Area**: 90% width × 80% height of screen
- **Ball Size**: 25×25 pixels, blue color
- **Ball Movement**: Random positioning within 40% height × 90% width boundaries

### 🎮 Game Mechanics

- **Attempts**: Exactly 10 attempts per game
- **Win Requirement**: 10 successful clicks (100% accuracy)
- **Score Display**: Real-time updates showing hits/attempts
- **Ball Repositioning**: After each click (hit or miss)
- **Game Completion**: Automatic check after 10th attempt

### 📝 Known Limitations

- No difficulty settings (ball speed, size)
- No sound effects or haptic feedback
- No high score persistence
- No timer mode or variations
- No multiplayer functionality
- Fixed ball size and color
- Manual game reset only (no auto-restart option)

### 🔧 Configuration

- Project: whatacatch
- Version: 1.0.0
- Private: true
- License: MIT
- Author: Mohammad Firman Syah

### 📦 Dependencies

**Production:**
- react: 19.1.0
- react-native: 0.81.5
- react-dom: 19.1.0
- react-native-web: ^0.21.0
- expo: ~54.0.22
- expo-status-bar: ~3.0.8
- @expo/metro-runtime: ~6.1.2

### 🎯 Initial Release Goals

This initial release focuses on:
1. ✅ Core ball-catching game mechanics
2. ✅ Clean and intuitive user interface
3. ✅ Cross-platform compatibility (iOS, Android, Web)
4. ✅ Accurate score tracking and game logic
5. ✅ Responsive design for various screen sizes
6. ✅ Complete documentation suite

### 🚀 Future Roadmap

Planned for upcoming releases:
- [ ] v1.1.0: Add difficulty levels and ball speed variations
- [ ] v1.2.0: Implement sound effects and haptic feedback
- [ ] v1.3.0: Add high score tracking with AsyncStorage
- [ ] v1.4.0: Create timer mode (30/60 second challenges)
- [ ] v1.5.0: Add customizable themes and ball colors
- [ ] v2.0.0: Multiplayer mode with leaderboards

---

## Version History

### Legend

- ✨ **Added**: New features
- 🔄 **Changed**: Changes in existing functionality
- 🐛 **Fixed**: Bug fixes
- 🗑️ **Deprecated**: Soon-to-be removed features
- ❌ **Removed**: Removed features
- 🔒 **Security**: Security improvements
- ⚡ **Performance**: Performance improvements

---

## [Unreleased]

### Planned Features

- Difficulty levels (easy, medium, hard) with varying ball sizes and speeds
- Sound effects for clicks, wins, and losses
- Haptic feedback on successful ball clicks
- High score tracking with local storage persistence
- Timer mode: score as many points as possible in 30/60 seconds
- Endless mode: play until first miss
- Visual effects and animations on ball click
- Achievement system (perfect game, speed records, etc.)
- Customizable ball colors and themes
- Dark mode support

### Under Consideration

- Multiplayer mode with real-time competition
- Online leaderboards and global rankings
- Power-ups (slow ball, larger ball, freeze time)
- Different game modes (moving ball patterns, multiple balls)
- Tutorial mode for new players
- Statistics tracking (accuracy rate, average time per click)
- Social sharing of high scores
- Accessibility improvements (voice guidance, larger targets)

---

## Release Notes

### v1.0.0 - Initial Release

This is the first public release of What A Catch - a fun and addictive ball-catching game. The game provides a solid foundation with:

- Simple yet challenging gameplay mechanics
- Clean and responsive user interface
- Cross-platform support (iOS, Android, Web)
- Accurate score tracking and game logic

**Target Users:** Casual gamers looking for a quick reflex test, React Native developers learning game development, or anyone who enjoys simple yet engaging mobile games.

**Note:** This is a development release. For production use, consider adding more features like sound effects, high score tracking, and difficulty levels.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for information on how to contribute to this project and report issues.

---

## Versioning Strategy

We use [Semantic Versioning](https://semver.org/):

- **MAJOR** version (X.0.0): Breaking changes, incompatible API changes
- **MINOR** version (0.X.0): New features, backward-compatible functionality additions
- **PATCH** version (0.0.X): Bug fixes, backward-compatible fixes

Example:
- 1.0.0 → 1.0.1: Bug fix (PATCH)
- 1.0.1 → 1.1.0: New feature (MINOR)
- 1.1.0 → 2.0.0: Breaking change (MAJOR)

---

**Last Updated:** November 5, 2025
