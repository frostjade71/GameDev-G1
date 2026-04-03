<div align="center">

# <a href="https://wordweavershccci.online"><img src="assets/menu/Word-Weavers.png" alt="Word Weavers Logo" width="400"></a>

![Production Status](https://img.shields.io/badge/Status-Archived-gray?style=for-the-badge)

> **Archive Notice**: This project is currently **inactive**, but we remain **open to future suggestions and contributions**. It is primarily kept for thesis and reference purposes.

A comprehensive web-based educational platform developed by Group 3 Computer Science Seniors at Holy Cross College of Carigara Incorporated in partial fulfillment of the requirements for the degree of Bachelor of Science in Computer Science. This interactive platform, created under the thesis titled "Developing Educational Games for High School Language Arts: Design Principles and Effectiveness," helps learners improve their English skills through immersive language arts web games featuring vocabulary building, grammar challenges, and social learning features.

</div>

## Project Overview

![Main Menu Preview](docs/screencapture-localhost-8080-menu-php-2026-02-15-12_51_18.webp)

**Word Weavers** is designed to help Junior High School students (Grades 7-10) learn English in a fun and engaging way, with the help from the teachers curated lessons that follow K-12 curriculum. Through interactive games, students can improve their vocabulary, grammar, reading comprehension, and communication skills while actually enjoying the learning process. The platform tracks student progress and provides meaningful insights, making it easier for both students and teachers to see real learning outcomes that align with K-12 assessment standards.

## Key Features

### Public Access

- Secure user registration with email verification
- OTP-based authentication system
- Real-time progress tracking and GWA (Grade Weighted Average) calculation
- Global leaderboards and achievement system
- Interactive game selection interface
- Classroom-based learning with curriculum-aligned lessons

### Game Experiences

- **Vocabworld**: Top-down educational vocabulary RPG with level-based progression
- Character customization and progression system
- Save/load game functionality
- Multiple game worlds and environments
- Auto-detection currency system (Essence & Shards)
- **Grammar Heroes**: Interactive grammar challenges (coming soon)

### Social Features

- Profile avatar
- Friends system with request management
- Favorites and bookmarking system
- Global Leaderboards
- Real-time notification system

### Teacher Console

- vocabulary wordbank management
- Course and lesson management
- Student management
- Real-time student performance analytics
- Individual student GWA monitoring

### Admin Console

- User moderation and management
- Profile management tools
- System audit logs and tracking
- System analytics and reporting
- Complete platform oversight

## Quick Start

### <img src="https://skillicons.dev/icons?i=docker" alt="Docker" height="40" style="vertical-align: middle;"> With Docker (Recommended)

```bash
git clone https://github.com/frostjade71/GameDev-G1 GameDev-G1
cd GameDev-G1
docker-compose up -d
```

Access the application:

- **Web Interface**: http://localhost:8080 or http://localhost/GameDev-G1
- **phpMyAdmin**: http://localhost:8081

Access the application at `http://localhost/GameDev-G1` (XAMPP) or `http://localhost:8080` (Docker).

> **Security Note**: Configure your email settings in `onboarding/otp/send_otp.php` for OTP verification!

## Game System

The platform implements an engaging educational game ecosystem:

### Vocabworld Features

1. **Character Selection**: Choose from Ethan, Emma, Amber, and more characters
2. **Currency System**: Dual currency with Essence and Shards
3. **Level Progression**: Advance through vocabulary challenges
4. **Save System**: Persistent game progress
5. **Multiple Worlds**: Diverse game environments

### Progression Rules

- **GWA Tracking**: Automatic grade calculation based on performance
- **Achievement System**: Unlock badges and rewards through gameplay
- **Leaderboard Rankings**: Compete globally with other learners
- **Social Integration**: Share progress and compare with friends

## Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,php,mysql,docker,vscode" alt="Technology Stack" />
</p>

## Security Features

- **Password Hashing**: bcrypt encryption for all passwords
- **Prepared Statements**: PDO with parameterized queries
- **Input Sanitization**: All user inputs are sanitized and validated
- **Session Management**: Secure session handling with HTTP-only cookies
- **Email Verification**: OTP-based account verification
- **SQL Injection Prevention**: Prepared statements throughout the application

## Usage Guide

1. **Register**: Create a new account and verify your email via OTP
2. **Profile Setup**: Complete your profile information
3. **Select Game**: Choose from available game modes
4. **Character Selection**: Pick your character and customize
5. **Play & Learn**: Progress through vocabulary challenges
6. **Track Progress**: Monitor your GWA and achievements
7. **Social Features**: Connect with friends and compare progress
8. **Favorites**: Bookmark content for quick access

## Contributing

Contributions are welcomed, although the project is now archived. Please read the [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## ©️License

This project is provided under a custom **Educational / Source Available License**. See the [LICENSE](LICENSE.md) file for details.

---

## **Credits** <img src="assets\menu\HCCCI.webp" alt="Word Weavers Logo" height="24" style="vertical-align: middle;"> Group 3 Computer Science Seniors

> #### Documentation & QA/Testers:

- Alfred Estares
- Loren Mae Pascual
- Jeric Ganancial
- Ria Jhen Boreres
- Ken Erickson Bacarisas

> #### **Developer**

- **Jaderby Peñaranda**

  [![Website](https://img.shields.io/badge/🌏-jaderbypenaranda.link-1e88e5)](https://gravatar.com/jaderbypenaranda) [![Email](https://img.shields.io/badge/📩-Contact-4caf50)](mailto:jaderbypenaranda@gmail.com)

---
## 🎉Final Recognition

This thesis project, **Word Weavers**, has been **successfully defended!** 

We would like to extend our deepest gratitude to all the survey responders, participants, and everyone who contributed to this tremendous work. Your feedback and support were invaluable in bringing this research to life. 

Thank you for being part of this journey!

---

<div align="left">
  <img src="assets/menu/ww_logo_main.webp" alt="Word Weavers Logo" height="40" style="vertical-align: middle; margin-right: 12px;">
  <span><b>Word Weavers</b></span>
  <span style="margin-left: 10px;"><i>Empowering Learners Through Interactive Education</i></span>
</div>


**Version**: 2.5.0
**Last Updated**: April 03, 2026
