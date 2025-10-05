# Changelog

All notable changes to AkademiTrack will be documented in this file.

The format is based on [[Keep a Changelog](https://keepachangelog.com/en/1.0.0/)](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [[Semantic Versioning](https://semver.org/spec/v2.0.0.html)](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 5-10-2025

Initial release of AkademiTrack

### Added
- **Encrypted Credential Storage** - Secure storage of Feide username, password, and school name
- **First-Time Setup Flow** - User-friendly configuration wizard for initial setup
- **Automatic Feide Login** - Automated authentication using Selenium WebDriver
- **STU Session Detection** - Intelligent identification of STU sessions from daily schedule
- **Class Conflict Detection** - Automatically identifies and skips STU sessions that overlap with regular classes
- **Automatic Attendance Registration** - Registers attendance when registration windows open
- **Real-Time Monitoring** - Efficient monitoring of registration windows
- **Activity Logging System** - Comprehensive logging with INFO, WARNING, ERROR, and DEBUG levels
- **Detailed Logging Mode** - Optional verbose logging for troubleshooting
- **System Notifications** - Queue-based notification system with priority handling
- **Settings Window** - Configurable preferences for logging, automation, and updates
- **Auto-Start Automation** - Optional automatic start of monitoring when app launches
- **Start with System** - Optional launch at system startup (Windows/macOS)
- **Automatic Update Checking** - Checks for new versions every 30 minutes
- **One-Click Updates** - Easy update download and installation via Velopack
- **Cross-Platform Support** - Windows, macOS, and Linux compatibility
- **Modern UI** - Clean Avalonia-based user interface
- **Tutorial System** - Built-in guidance for first-time users

### Technical Details
- Built with C# and .NET
- Avalonia UI framework for cross-platform desktop support
- Selenium WebDriver for secure Feide authentication
- Velopack for automatic updates
- MVVM architecture pattern
- Efficient API usage (one schedule fetch per day)
- Encrypted local credential storage

### Known Issues
- **Linux Auto-Start Bug** - "Start with system" functionality does not work on Linux. Will be fixed in a future update.

### Security
- All credentials encrypted before storage
- No data transmitted to external servers (except iSkole/Feide)
- No telemetry or usage tracking
- Open source for community verification

---

## Future Releases

Stay tuned for upcoming features and improvements. Check the GitHub repository for the latest development activity.

### Planned Features
- Fix for Linux auto-start functionality
- Additional notification customization
- Enhanced error recovery
- Performance optimizations
- UI/UX improvements based on user feedback

---

## Version History

### Release Links
- [[v1.0.0](https://github.com/CyberGutta/AkademiTrack/releases/tag/v1.0.0)](https://github.com/CyberGutta/AkademiTrack/releases/tag/v1.0.0) - October 5, 2025

### GitHub Releases
For binary downloads and release notes, visit:
https://github.com/CyberGutta/AkademiTrack/releases

---

## How to Update

AkademiTrack automatically checks for updates every 30 minutes while running.

**Manual Update Check:**
1. Open AkademiTrack
2. Click "Innstillinger" (Settings)
3. Go to "Oppdateringer" (Updates) section
4. Click "Sjekk etter oppdateringer" (Check for updates)
5. If update available, click "Last ned og installer" (Download and install)

**Automatic Updates:**
- Notification appears when update is available
- Click notification to start update process
- App downloads, installs, and restarts automatically
- Your settings and credentials are preserved

---

## Contributing to Changelog

When contributing to AkademiTrack, please update this changelog with your changes:

### Categories
- **Added** - New features
- **Changed** - Changes to existing functionality
- **Deprecated** - Features that will be removed in future versions
- **Removed** - Removed features
- **Fixed** - Bug fixes
- **Security** - Security improvements

### Format
```markdown
## [Version] - YYYY-MM-DD

### Added
- Description of new feature

### Fixed
- Description of bug fix
```

---

## Release Notes Archive

Detailed release notes for each version are available on the GitHub releases page:
https://github.com/CyberGutta/AkademiTrack/releases

---

## Reporting Issues

Found a bug or have a feature request?

1. Check existing issues: https://github.com/CyberGutta/AkademiTrack/issues
2. Create a new issue if needed
3. Include version number, OS, and detailed description

---

## Stay Updated

- **Watch the repository** on GitHub for release notifications
- **Star the project** to show support
- **Check Settings → Updates** regularly for new versions

---

**Last Updated:** October 5, 2025