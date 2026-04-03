# System Architecture

> **Word Weavers — Educational Gaming Platform** — Vanilla PHP 8 · MySQL 8 · Docker · XAMPP

---

## 1 · High‑Level Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#4F46E5', 'primaryTextColor': '#fff', 'primaryBorderColor': '#3730A3', 'lineColor': '#6366F1', 'secondaryColor': '#F59E0B', 'tertiaryColor': '#10B981', 'background': '#F8FAFC', 'mainBkg': '#EEF2FF', 'nodeBorder': '#4338CA', 'clusterBkg': '#F1F5F9', 'clusterBorder': '#CBD5E1', 'titleColor': '#1E293B', 'edgeLabelBackground': '#fff', 'fontSize': '14px' }, 'flowchart': { 'rankSpacing': 55, 'nodeSpacing': 35, 'curve': 'basis' }}}%%

graph TD
    %% ── Users ──
    STU["👨🎓 Student"]
    TCH["👩🏫 Teacher"]
    ADM["🔑 Admin"]

    STU & TCH & ADM --> BROWSER["🌐 Browser<br/>HTML · CSS · JS<br/>Canvas Game Engine"]

    BROWSER -->|"HTTP :8080 / :80"| APACHE["⚙️ Apache + PHP 8‑FPM<br/>(XAMPP / Docker)"]
    APACHE --> ENTRY["📡 Entry Points<br/>index.php · menu.php"]
    ENTRY --> APP["📦 Application Layer<br/>(onboarding/ · navigation/ · MainGame/)"]
    APP --> DB[("💾 MySQL 8.0<br/>Database: school_portal")]
    APP -->|"SMTP"| MAIL["📧 PHPMailer<br/>OTP Emails"]
    BROWSER -.->|"Font Awesome CDN"| CDN["🌍 CDN Resources"]
    PMA["🛠️ phpMyAdmin :8081"] -.-> DB

    classDef userNode fill:#818CF8,stroke:#4338CA,stroke-width:2px,color:#fff,font-weight:bold
    classDef browserNode fill:#60A5FA,stroke:#2563EB,stroke-width:2px,color:#fff
    classDef serverNode fill:#06B6D4,stroke:#0E7490,stroke-width:2px,color:#fff
    classDef appNode fill:#8B5CF6,stroke:#6D28D9,stroke-width:2px,color:#fff
    classDef dbNode fill:#FBBF24,stroke:#D97706,stroke-width:2px,color:#1E293B
    classDef externalNode fill:#34D399,stroke:#059669,stroke-width:2px,color:#fff
    classDef toolNode fill:#94A3B8,stroke:#64748B,stroke-width:2px,color:#fff

    class STU,TCH,ADM userNode
    class BROWSER browserNode
    class APACHE serverNode
    class ENTRY,APP appNode
    class DB dbNode
    class MAIL,CDN externalNode
    class PMA toolNode
```

---

## 2 · Infrastructure & Docker

The system runs as **three Docker containers** on a single bridge network (`app-network`), or natively via XAMPP.

| Service | Image | Port | Role |
|---|---|---|---|
| **web** | Custom build (`Dockerfile` — `php:8.0-apache`) | `:8080 → :80` | Apache web server with PHP 8, serves all application files |
| **db** | `mysql:8.0` | `:3306` | Persistent data store; database `school_portal` |
| **phpmyadmin** | `phpmyadmin/phpmyadmin` | `:8081 → :80` | Database admin GUI (dev only) |

**Volume mounts:** The entire project root is mounted into the web container (`/var/www/html`). A named volume `mysql_data` persists MySQL data. Environment variables (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`) are injected from `.env` via the `EnvLoader` class.

**Dockerfile highlights:**
- Base image: `php:8.0-apache`
- Extensions: `gd`, `zip`, `pdo`, `pdo_mysql`, `mysqli`
- Apache `mod_rewrite` enabled
- Permissions: `www-data` ownership on `/var/www/html`

```
docker-compose.yml
├── web          → Dockerfile (project root)
├── db           → mysql:8.0
└── phpmyadmin   → phpmyadmin/phpmyadmin

.env / .env.production
├── DB_HOST
├── DB_NAME
├── DB_USER
└── DB_PASS
```

---

## 3 · Application Architecture

### 3.1 · Request Lifecycle

```
Browser  ──HTTP──▸  Apache (mod_rewrite)
                         │
                    .htaccess (caching, GZIP, rewrites)
                         │
              ┌──────────┼──────────┐
              │          │          │
         index.php   menu.php   Direct page access
              │          │          │
              └──────────┼──────────┘
                         │
                  onboarding/config.php
                  ├── loads .env via EnvLoader
                  ├── establishes PDO connection
                  ├── starts session
                  └── provides auth functions
```

The system uses a **multi-entry-point** architecture. `index.php` serves as the public landing page, `menu.php` is the authenticated dashboard, and individual pages under `navigation/`, `MainGame/`, etc. are accessed directly. The `.htaccess` handles browser caching, GZIP compression, and cache-control headers.

### 3.2 · Directory Structure

```
project-root/
│
├── index.php                    # 🏠 Public landing page (redirects if logged in)
├── menu.php                     # 📋 Main dashboard (authenticated hub)
├── main.php                     # 🔀 Redirect helper
├── .htaccess                    # ⚙️ Apache caching, GZIP, rewrite rules
├── styles.css                   # 🎨 Landing page styles
├── script.js                    # 📜 Landing page scripts
├── menu.css                     # 🎨 Dashboard styles
├── menu.js                      # 📜 Dashboard scripts
│
├── onboarding/                  # 🔐 Authentication & Registration
│   ├── config.php               # Database connection, session, auth helpers
│   ├── login.php                # Login page
│   ├── register.php             # Registration page
│   ├── logout.php               # Session destruction
│   └── otp/                     # OTP email verification
│       ├── send_otp.php         # OTP generation & email dispatch
│       ├── verify.php           # OTP verification page
│       ├── resend_otp.php       # Resend OTP handler
│       └── PHPMailer/           # PHPMailer library
│
├── includes/                    # 🛠️ Shared utilities & components
│   ├── EnvLoader.php            # .env file parser class
│   ├── Logger.php               # AuditLogger class + logAudit() helper
│   ├── greeting.php             # Time-based greeting generator
│   ├── favicon.php              # Favicon include partial
│   ├── page-loader.php          # Page loading animation partial
│   ├── loader.css               # Loader styles
│   ├── mobile-sidebar.css       # Mobile responsive sidebar styles
│   ├── mobile-sidebar.js        # Mobile sidebar toggle logic
│   ├── crop-modal.css           # Image crop modal styles
│   ├── gwa_updater.php          # GWA calculation logic
│   ├── initialize_gwa.php       # GWA initialization
│   ├── update_gwa.php           # GWA update handler
│   └── check_gwa_table.php      # GWA table validation
│
├── navigation/                  # 📱 App navigation & features
│   ├── notification.php         # Notification center page
│   ├── notification.css         # Notification styles
│   ├── notification.js          # Notification logic
│   ├── get_notification_count.php
│   ├── send_friend_request.php  # Friend request handler
│   ├── accept_friend_request.php
│   ├── decline_friend_request.php
│   ├── cancel_friend_request.php
│   ├── decline_all_requests.php
│   ├── remove_friend.php
│   ├── dismiss_notification.php
│   │
│   ├── profile/                 # 👤 User profile
│   │   ├── profile.php          # Profile page
│   │   ├── profile.css
│   │   └── profile.js
│   │
│   ├── friends/                 # 👥 Friends system
│   │   ├── friends.php          # Friends list page
│   │   ├── friends.css / .js
│   │   ├── friends_ajax.php     # AJAX friend operations
│   │   ├── crescent_ajax.php    # Crescent currency AJAX
│   │   ├── user-profile.php     # View other user's profile
│   │   └── user-profile.css / .js
│   │
│   ├── favorites/               # ⭐ Bookmarks
│   │   ├── favorites.php
│   │   ├── favorites.css / .js
│   │
│   ├── leaderboards/            # 🏆 Rankings
│   │   ├── leaderboards.php
│   │   ├── leaderboards.css
│   │   └── get_leaderboard.php  # AJAX leaderboard data
│   │
│   ├── shared/                  # 🧩 Shared navigation components
│   │   ├── navigation.css       # Navigation bar styles
│   │   ├── navigation.js        # Navigation bar logic
│   │   ├── notification-badge.js
│   │   └── profile-dropdown.js
│   │
│   ├── teacher/                 # 👩🏫 Teacher console
│   │   ├── dashboard.php        # Teacher dashboard
│   │   ├── lessons.php          # Lesson management
│   │   ├── create_lesson.php    # Lesson creator
│   │   ├── edit_lesson.php      # Lesson editor
│   │   ├── save_lesson.php      # Lesson save handler
│   │   ├── delete_lesson.php    # Lesson deletion
│   │   ├── fetch_lessons.php    # AJAX lesson data
│   │   ├── vocabulary.php       # Vocabulary wordbank
│   │   ├── vocabworld.php       # VocabWorld game management
│   │   ├── students.php         # Student list & analytics
│   │   ├── api/                 # Teacher API endpoints
│   │   │   ├── get_game_access.php
│   │   │   ├── update_game_access.php
│   │   │   └── vocabulary_crud.php
│   │   └── assets/              # Teacher console assets
│   │
│   └── admin/                   # 🔑 Admin console
│       ├── dashboard.php        # Admin dashboard & stats
│       ├── user-management.php  # User CRUD management
│       ├── analytics.php        # System analytics & reports
│       ├── audit-logs.php       # Audit log viewer
│       ├── api/                 # Admin API endpoints
│       │   ├── dashboard-stats.php
│       │   └── get_users.php
│       └── assets/              # Admin console assets
│
├── MainGame/                    # 🎮 Game engines
│   ├── vocabworld/              # VocabWorld RPG
│   │   ├── index.php            # Game lobby / world select
│   │   ├── game.php             # 🎮 Main game engine (Canvas)
│   │   ├── game.css / style.css # Game styles
│   │   ├── script.js            # Game engine logic
│   │   ├── vocabulary_data.php  # Vocabulary data loader
│   │   ├── save_progress.php    # Progress save handler
│   │   ├── save_character.php   # Character save handler
│   │   ├── shard_manager.php    # Currency (Shards) manager
│   │   ├── charactermenu/       # Character selection & shop
│   │   │   ├── character.php    # Character selection page
│   │   │   ├── shop_characters.php
│   │   │   ├── edit_character.php
│   │   │   ├── convert.php      # Currency conversion
│   │   │   ├── shard_manager.php / shard_history.php
│   │   │   └── purchase_character.php
│   │   ├── learnvocabmenu/      # Vocabulary learning interface
│   │   │   ├── learn.php        # Learn hub
│   │   │   ├── grade7-10.php    # Grade-level vocabulary
│   │   │   ├── vocabulary.php   # Vocabulary viewer
│   │   │   └── view_lesson.php  # Lesson content viewer
│   │   ├── api/                 # Game API endpoints
│   │   │   ├── vocabulary.php
│   │   │   ├── essence_manager.php
│   │   │   ├── level_manager.php
│   │   │   ├── update_essence.php
│   │   │   └── update_level.php
│   │   ├── instructions/        # Game instructions
│   │   ├── loaders/             # Game loading screens
│   │   └── loading/             # Loading animations
│   │
│   └── grammarheroes/           # Grammar Heroes (coming soon)
│
├── play/                        # 🎯 Game selection
│   ├── game-selection.php
│   ├── game-selection.css / .js
│
├── settings/                    # ⚙️ User settings
│   ├── settings.php
│   ├── settings.css / .js
│
├── overview/                    # 📊 Student overview
│   ├── overview.php
│   ├── overview.css / .js
│
├── credits/                     # 🏅 Credits page
│   ├── credits.php
│   ├── credits.css / .js
│   └── images/
│
├── api/                         # 🔌 Root API endpoints
│   ├── admin-log.php            # Admin action logging
│   └── delete-user.php          # User deletion endpoint
│
├── assets/                      # 📁 Static assets
│   ├── favicon/                 # Favicon files
│   ├── banner/                  # Banner images
│   ├── menu/                    # Menu UI assets
│   ├── frames/                  # Profile frame images
│   ├── selection/               # Game selection assets
│   ├── sounds/                  # Sound effects
│   ├── badges/                  # Achievement badges
│   └── pixels/                  # Pixel art assets
│
├── uploads/                     # 📤 User-uploaded files
├── fonts/                       # 🔤 Custom fonts
│
├── database/                    # 💾 Database management
│   ├── migrations/              # Schema migration files
│   ├── run_migration.php        # Migration runner
│   ├── backup/                  # Database backups
│   ├── server/                  # Server-specific configs
│   └── docker/                  # Docker DB configs
│
├── docs/                        # 📚 Documentation
│   ├── documentation.php        # Docs page
│   ├── privacy.php              # Privacy policy
│   ├── terms.php                # Terms of service
│   ├── student-guide.php        # Student guide
│   ├── support.php              # Support page
│   ├── changelog.php            # Changelog
│   ├── surveys/                 # Survey documents
│   └── system_design/           # Architecture docs
│
├── docker-compose.yml
├── Dockerfile
├── .env / .env.production
├── .htaccess
├── .gitignore
├── LICENSE.md
└── README.md
```

### 3.3 · Core Module Dependency Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#8B5CF6', 'primaryTextColor': '#fff', 'lineColor': '#6366F1', 'fontSize': '13px' }, 'flowchart': { 'rankSpacing': 40, 'nodeSpacing': 25, 'curve': 'basis' }}}%%

graph LR
    ENV["EnvLoader.php"] --> CONFIG["config.php<br/>(PDO + Sessions)"]
    CONFIG --> AUTH["Auth Functions<br/>(isLoggedIn, requireLogin)"]
    CONFIG --> LOGGER["Logger.php<br/>(AuditLogger)"]
    CONFIG --> GWA["gwa_updater.php<br/>(GWA Calculator)"]
    CONFIG --> GREETING["greeting.php"]
    AUTH --> PAGES["Pages & Navigation"]

    classDef core fill:#8B5CF6,stroke:#6D28D9,stroke-width:2px,color:#fff
    class ENV,CONFIG,AUTH,LOGGER,GWA,GREETING,PAGES core
```

| Module | File | Responsibility |
|---|---|---|
| **Env Loader** | `includes/EnvLoader.php` | Parses `.env` file into `$_ENV`, `$_SERVER`, and `putenv()` |
| **Config** | `onboarding/config.php` | PDO database connection, session management, auth helper functions |
| **Auth** | `onboarding/config.php` | `isLoggedIn()`, `requireLogin()`, `redirectIfLoggedIn()` |
| **Audit Logger** | `includes/Logger.php` | `AuditLogger` class + `logAudit()` global helper; writes to `audit_logs` |
| **GWA Updater** | `includes/gwa_updater.php` | Calculates and updates Grade Weighted Average from game scores |
| **Greeting** | `includes/greeting.php` | Time-based greeting generator (Good Morning, etc.) |
| **Page Loader** | `includes/page-loader.php` | Animated page transition splash screen |
| **Mobile Sidebar** | `includes/mobile-sidebar.js` | Responsive hamburger menu toggle for mobile views |

---

## 4 · Pages by Role

### 👨🎓 Student Pages

| Page | File | Description |
|---|---|---|
| Landing Page | `index.php` | Public landing with features showcase, redirects if logged in |
| Main Menu | `menu.php` | Authenticated dashboard hub with sidebar navigation |
| Game Selection | `play/game-selection.php` | Choose from available game modes |
| VocabWorld Lobby | `MainGame/vocabworld/index.php` | World selection & game entry |
| VocabWorld Game | `MainGame/vocabworld/game.php` | Main RPG game engine (Canvas-based) |
| Character Menu | `MainGame/vocabworld/charactermenu/character.php` | Character selection & customization |
| Character Shop | `MainGame/vocabworld/charactermenu/shop_characters.php` | Purchase characters with Shards |
| Character Editor | `MainGame/vocabworld/charactermenu/edit_character.php` | Edit character appearance |
| Currency Convert | `MainGame/vocabworld/charactermenu/convert.php` | Essence ↔ Shard conversion |
| Shard History | `MainGame/vocabworld/charactermenu/shard_history.php` | Transaction history |
| Learn Vocab Hub | `MainGame/vocabworld/learnvocabmenu/learn.php` | Vocabulary learning menu |
| Grade 7–10 Vocab | `MainGame/vocabworld/learnvocabmenu/grade7-10.php` | Grade-level vocabulary lists |
| View Lesson | `MainGame/vocabworld/learnvocabmenu/view_lesson.php` | Lesson content viewer |
| Vocabulary | `MainGame/vocabworld/learnvocabmenu/vocabulary.php` | Vocabulary browser |
| Profile | `navigation/profile/profile.php` | Personal profile editor |
| Friends | `navigation/friends/friends.php` | Friends list & management |
| User Profile | `navigation/friends/user-profile.php` | View another user's profile |
| Favorites | `navigation/favorites/favorites.php` | Bookmarked content |
| Leaderboards | `navigation/leaderboards/leaderboards.php` | Global rankings |
| Notifications | `navigation/notification.php` | Notification center |
| Overview | `overview/overview.php` | Student progress overview |
| Settings | `settings/settings.php` | Account settings |
| Credits | `credits/credits.php` | Platform credits |

### 👩🏫 Teacher Pages

| Page | File | Description |
|---|---|---|
| Dashboard | `navigation/teacher/dashboard.php` | Teacher overview & quick actions |
| Lessons | `navigation/teacher/lessons.php` | Lesson management list |
| Create Lesson | `navigation/teacher/create_lesson.php` | New lesson creator form |
| Edit Lesson | `navigation/teacher/edit_lesson.php` | Lesson content editor |
| Vocabulary | `navigation/teacher/vocabulary.php` | Vocabulary wordbank management |
| VocabWorld Mgmt | `navigation/teacher/vocabworld.php` | VocabWorld game configuration |
| Students | `navigation/teacher/students.php` | Student list & GWA analytics |

### 🔑 Admin Pages

| Page | File | Description |
|---|---|---|
| Dashboard | `navigation/admin/dashboard.php` | System overview & statistics |
| User Management | `navigation/admin/user-management.php` | User CRUD & moderation |
| Analytics | `navigation/admin/analytics.php` | System-wide analytics & reports |
| Audit Logs | `navigation/admin/audit-logs.php` | Full audit log viewer |

### 📚 Documentation Pages

| Page | File | Description |
|---|---|---|
| Documentation | `docs/documentation.php` | Platform documentation |
| Privacy Policy | `docs/privacy.php` | Privacy policy page |
| Terms of Service | `docs/terms.php` | Terms of service |
| Student Guide | `docs/student-guide.php` | How-to for students |
| Support | `docs/support.php` | Support & contact |
| Changelog | `docs/changelog.php` | Version history |

---

## 5 · Actions & API Endpoints

### 🔐 Authentication Actions

| Action | File | What it does |
|---|---|---|
| Login | `onboarding/login.php` | Authenticates user, creates session |
| Register | `onboarding/register.php` | Creates new user account |
| Logout | `onboarding/logout.php` | Destroys session, clears cookies |
| Send OTP | `onboarding/otp/send_otp.php` | Generates OTP, sends via PHPMailer |
| Verify OTP | `onboarding/otp/verify.php` | Validates OTP code |
| Resend OTP | `onboarding/otp/resend_otp.php` | Regenerates & resends OTP |

### 🎮 Game Actions

| Action | File | What it does |
|---|---|---|
| Save Progress | `MainGame/vocabworld/save_progress.php` | Persists game progress to database |
| Save Character | `MainGame/vocabworld/save_character.php` | Saves character selection |
| Purchase Character | `MainGame/vocabworld/charactermenu/purchase_character.php` | Processes character shop purchase |
| Currency Conversion | `MainGame/vocabworld/charactermenu/process_conversion.php` | Essence ↔ Shard exchange |

### 👥 Social Actions

| Action | File | What it does |
|---|---|---|
| Send Friend Request | `navigation/send_friend_request.php` | Sends friend request notification |
| Accept Friend Request | `navigation/accept_friend_request.php` | Accepts & creates friendship |
| Decline Friend Request | `navigation/decline_friend_request.php` | Declines individual request |
| Decline All Requests | `navigation/decline_all_requests.php` | Bulk decline all pending requests |
| Cancel Friend Request | `navigation/cancel_friend_request.php` | Cancels sent request |
| Remove Friend | `navigation/remove_friend.php` | Removes existing friendship |
| Dismiss Notification | `navigation/dismiss_notification.php` | Marks notification as read |

### 👩🏫 Teacher Actions

| Action | File | What it does |
|---|---|---|
| Save Lesson | `navigation/teacher/save_lesson.php` | Creates/updates lesson content |
| Delete Lesson | `navigation/teacher/delete_lesson.php` | Removes a lesson |
| Fetch Lessons | `navigation/teacher/fetch_lessons.php` | AJAX lesson data retrieval |

### 🔌 JSON API Endpoints

| Endpoint | File | Returns |
|---|---|---|
| Dashboard Stats | `navigation/admin/api/dashboard-stats.php` | Admin dashboard statistics |
| Get Users | `navigation/admin/api/get_users.php` | User list for admin management |
| Game Access | `navigation/teacher/api/get_game_access.php` | Game access configuration |
| Update Game Access | `navigation/teacher/api/update_game_access.php` | Toggle game access for students |
| Vocabulary CRUD | `navigation/teacher/api/vocabulary_crud.php` | Vocabulary wordbank CRUD |
| Vocabulary Data | `MainGame/vocabworld/api/vocabulary.php` | Vocabulary data for game engine |
| Essence Manager | `MainGame/vocabworld/api/essence_manager.php` | Essence currency operations |
| Level Manager | `MainGame/vocabworld/api/level_manager.php` | Level progression data |
| Update Essence | `MainGame/vocabworld/api/update_essence.php` | Update essence balance |
| Update Level | `MainGame/vocabworld/api/update_level.php` | Update player level |
| Get Leaderboard | `navigation/leaderboards/get_leaderboard.php` | Leaderboard rankings data |
| Friends AJAX | `navigation/friends/friends_ajax.php` | Async friend operations |
| Crescent AJAX | `navigation/friends/crescent_ajax.php` | Crescent currency operations |
| Notification Count | `navigation/get_notification_count.php` | Unread notification count |
| Admin Log | `api/admin-log.php` | Admin action logging |
| Delete User | `api/delete-user.php` | User account deletion |

---

## 6 · Database Schema

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FBBF24', 'primaryTextColor': '#1E293B', 'lineColor': '#D97706', 'fontSize': '12px' }}}%%

erDiagram
    users {
        BIGINT id PK
        VARCHAR username
        VARCHAR email UK
        VARCHAR password
        VARCHAR role "student | teacher | admin"
        VARCHAR profile_image
        DATETIME last_login
        DATETIME created_at
    }

    user_sessions {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR session_id
        DATETIME last_activity
        DATETIME created_at
    }

    otp_codes {
        BIGINT id PK
        VARCHAR email
        VARCHAR otp_code
        DATETIME expires_at
        DATETIME created_at
    }

    game_progress {
        BIGINT id PK
        BIGINT user_id FK
        INT level
        INT score
        INT essence
        INT shards
        JSON progress_data
        DATETIME updated_at
    }

    character_selections {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR character_name
        JSON customization_data
        BOOLEAN is_active
        DATETIME created_at
    }

    vocabulary_words {
        BIGINT id PK
        VARCHAR word
        VARCHAR definition
        VARCHAR example_sentence
        INT grade_level
        VARCHAR category
        DATETIME created_at
    }

    lessons {
        BIGINT id PK
        BIGINT teacher_id FK
        VARCHAR title
        TEXT content
        INT grade_level
        VARCHAR status
        DATETIME created_at
    }

    friendships {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT friend_id FK
        ENUM status "pending | accepted | declined"
        DATETIME created_at
    }

    notifications {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR type
        TEXT message
        JSON data
        BOOLEAN is_read
        DATETIME created_at
    }

    favorites {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR item_type
        BIGINT item_id
        DATETIME created_at
    }

    gwa_records {
        BIGINT id PK
        BIGINT user_id FK
        DECIMAL gwa_value
        JSON score_breakdown
        DATETIME calculated_at
    }

    audit_logs {
        BIGINT id PK
        BIGINT user_id
        VARCHAR username
        VARCHAR action
        TEXT details
        VARCHAR ip_address
        VARCHAR user_agent
        DATETIME created_at
    }

    users ||--o{ user_sessions : "has sessions"
    users ||--o{ game_progress : "tracks"
    users ||--o{ character_selections : "owns"
    users ||--o{ friendships : "has"
    users ||--o{ notifications : "receives"
    users ||--o{ favorites : "bookmarks"
    users ||--o{ gwa_records : "earns"
    users ||--o{ audit_logs : "generates"
    users ||--o{ lessons : "creates (teacher)"
```

### Key Relationships

- **users → user_sessions**: 1:many; active session tracking with last activity timestamps
- **users → game_progress**: 1:many; tracks level, score, essence, and shards per game
- **users → character_selections**: 1:many; owned characters with customization data
- **users → friendships**: 1:many; bidirectional friend connections with status
- **users → notifications**: 1:many; friend requests, crescent gifts, system alerts
- **users → gwa_records**: 1:many; Grade Weighted Average calculations over time
- **users → audit_logs**: 1:many; every system action logged with IP & user agent
- **users → lessons**: 1:many; teacher-created educational content

---

## 7 · External Integrations

| Service | Usage | Called From |
|---|---|---|
| **PHPMailer (SMTP)** | Sends OTP verification emails during registration | `onboarding/otp/send_otp.php` |
| **Font Awesome CDN** | Icon library for all UI components | Browser‑side (CSS include) |
| **Google Fonts** | Custom typography (Inter, Outfit, etc.) | Browser‑side (CSS include) |

---

## 8 · Security Model

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '13px' }}}%%

flowchart LR
    A["Request"] --> B{"Authenticated?"}
    B -->|No| C["Redirect → Login"]
    B -->|Yes| D{"Role Check<br/>(session role)"}
    D -->|Unauthorized| E["403 / Redirect"]
    D -->|Authorized| F["Load Page"]
    F --> G["Audit Log"]

    style A fill:#60A5FA,stroke:#2563EB,color:#fff
    style C fill:#EF4444,stroke:#B91C1C,color:#fff
    style E fill:#EF4444,stroke:#B91C1C,color:#fff
    style F fill:#4ADE80,stroke:#16A34A,color:#fff
    style G fill:#FBBF24,stroke:#D97706,color:#1E293B
```

| Layer | Mechanism |
|---|---|
| **Authentication** | PHP sessions with `session_start()`, `isLoggedIn()` checks |
| **Email Verification** | OTP-based account verification via PHPMailer SMTP |
| **Password Storage** | bcrypt hashing for all passwords |
| **Authorization** | Session-based role checking (`$_SESSION['role']` — `admin`, `teacher`, `student`) |
| **Input Validation** | PDO prepared statements for all SQL queries |
| **Input Sanitization** | `htmlspecialchars()` on all user-facing output |
| **Audit Trail** | `AuditLogger` class logs every mutation with actor, IP, and user agent |
| **Session Tracking** | `user_sessions` table tracks active sessions with last activity |
| **Caching Security** | `.htaccess` sets no-cache for API endpoints, controlled caching for static assets |
| **GZIP Compression** | `mod_deflate` configured for text, HTML, CSS, JS, and font content types |

---

## 9 · Frontend Architecture

The frontend is **server‑rendered PHP** enhanced with client‑side JavaScript for interactivity and a **Canvas-based game engine** for the VocabWorld RPG.

| Technology | Purpose |
|---|---|
| **Vanilla CSS** | Custom styles per page/component (no framework dependency) |
| **Font Awesome 6** | Icon system across all pages |
| **Canvas API** | VocabWorld RPG game engine rendering |
| **AJAX (Fetch/XHR)** | Asynchronous data loading for leaderboards, notifications, friends |
| **Page Loader** | `page-loader.php` — animated splash screen transitions |
| **Mobile Sidebar** | `mobile-sidebar.js` — responsive hamburger navigation |
| **Profile Dropdown** | `profile-dropdown.js` — user menu with avatar |
| **Notification Badge** | `notification-badge.js` — real-time unread count |

### Shared Components (includes/)

Reusable UI components included across pages:

| Component | File | Used By |
|---|---|---|
| Page Loader | `includes/page-loader.php` | All authenticated pages |
| Favicon | `includes/favicon.php` | All pages |
| Greeting | `includes/greeting.php` | `menu.php` header |
| Mobile Sidebar CSS | `includes/mobile-sidebar.css` | All pages (responsive) |
| Mobile Sidebar JS | `includes/mobile-sidebar.js` | All pages (responsive) |
| Loader CSS | `includes/loader.css` | All pages with loading states |
| Crop Modal CSS | `includes/crop-modal.css` | Profile image upload |

### Shared Navigation (navigation/shared/)

| Component | File | Purpose |
|---|---|---|
| Navigation CSS | `navigation/shared/navigation.css` | Consistent navigation bar styles |
| Navigation JS | `navigation/shared/navigation.js` | Navigation bar behavior |
| Notification Badge | `navigation/shared/notification-badge.js` | Live notification count updates |
| Profile Dropdown | `navigation/shared/profile-dropdown.js` | User avatar dropdown menu |

---

## 10 · Detailed Component Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#4F46E5', 'primaryTextColor': '#fff', 'primaryBorderColor': '#3730A3', 'lineColor': '#6366F1', 'secondaryColor': '#F59E0B', 'tertiaryColor': '#10B981', 'background': '#F8FAFC', 'mainBkg': '#EEF2FF', 'nodeBorder': '#4338CA', 'clusterBkg': '#F1F5F9', 'clusterBorder': '#CBD5E1', 'titleColor': '#1E293B', 'edgeLabelBackground': '#fff', 'fontSize': '12px' }, 'flowchart': { 'rankSpacing': 60, 'nodeSpacing': 30, 'curve': 'basis' }}}%%

graph TD
    %% ═══════════════════════════════════════
    %% LAYER 1 — Actors
    %% ═══════════════════════════════════════
    subgraph USERS["🎭 Actors"]
        direction LR
        STU["👨🎓 Student"]
        TCH["👩🏫 Teacher"]
        ADM["🔑 Admin"]
    end

    USERS -->|"HTTPS"| BROWSER["🌐 Browser<br/>HTML · CSS · JS<br/>Canvas Game Engine"]

    %% ═══════════════════════════════════════
    %% LAYER 2 — Infrastructure
    %% ═══════════════════════════════════════
    subgraph INFRA["🐳 Infrastructure"]
        direction LR
        APACHE["⚙️ Apache + PHP 8<br/>(XAMPP / Docker)"]
        PMA["🛠️ phpMyAdmin<br/>:8081"]
    end

    BROWSER -->|"HTTP :8080 / :80"| APACHE
    APACHE --> HTACCESS[".htaccess<br/>Caching · GZIP · Rewrites"]
    HTACCESS --> ENTRY["📡 Entry Points<br/>index.php · menu.php"]

    %% ═══════════════════════════════════════
    %% LAYER 3 — Core Modules
    %% ═══════════════════════════════════════
    subgraph CORE["⚙️ Core Modules"]
        direction LR
        ENV["EnvLoader.php<br/>Parse .env"]
        CONFIG["config.php<br/>PDO · Sessions"]
        LOGGER["Logger.php<br/>AuditLogger"]
        GWA["gwa_updater.php<br/>GWA Calculator"]
        GREETING["greeting.php"]
    end

    ENTRY --> CORE
    ENV --> CONFIG
    CONFIG --> LOGGER

    %% ═══════════════════════════════════════
    %% LAYER 4 — Onboarding
    %% ═══════════════════════════════════════
    subgraph ONBOARD["🔐 Onboarding · onboarding/"]
        direction LR
        LOGIN["login.php"]
        REGISTER["register.php"]
        LOGOUT["logout.php"]
        OTP["otp/<br/>send · verify · resend"]
    end

    ENTRY --> ONBOARD

    %% ═══════════════════════════════════════
    %% LAYER 5 — Shared UI Components
    %% ═══════════════════════════════════════
    subgraph SHARED["🧩 Shared Components · includes/ · navigation/shared/"]
        direction LR
        S_LOADER["page-loader.php<br/>loader.css"]
        S_SIDEBAR["mobile-sidebar<br/>.css · .js"]
        S_NAV["navigation<br/>.css · .js"]
        S_MISC["notification-badge.js<br/>profile-dropdown.js"]
    end

    CORE --> SHARED

    %% ═══════════════════════════════════════
    %% LAYER 6 — Student Pages
    %% ═══════════════════════════════════════
    subgraph S_PAGES["👨🎓 Student Features"]
        direction LR
        SP1["menu.php<br/>Dashboard"]
        SP2["game-selection.php"]
        SP3["overview.php"]
        SP4["settings.php"]
        SP5["credits.php"]
    end

    subgraph SOCIAL["👥 Social Features"]
        direction LR
        SO1["profile.php"]
        SO2["friends.php<br/>user-profile.php"]
        SO3["favorites.php"]
        SO4["leaderboards.php"]
        SO5["notification.php"]
    end

    CORE --> S_PAGES
    CORE --> SOCIAL

    %% ═══════════════════════════════════════
    %% LAYER 7 — VocabWorld Game
    %% ═══════════════════════════════════════
    subgraph GAME["🎮 VocabWorld · MainGame/vocabworld/"]
        direction LR
        G1["index.php<br/>Game Lobby"]
        G2["game.php<br/>Canvas Engine"]
        G3["vocabulary_data.php"]
        G4["save_progress.php<br/>save_character.php"]
        G5["shard_manager.php"]
    end

    subgraph CHAR["🧙 Character System · charactermenu/"]
        direction LR
        C1["character.php"]
        C2["shop_characters.php"]
        C3["edit_character.php"]
        C4["convert.php"]
        C5["shard_history.php"]
    end

    subgraph LEARN["📖 Learn Vocab · learnvocabmenu/"]
        direction LR
        L1["learn.php"]
        L2["grade7-10.php"]
        L3["vocabulary.php"]
        L4["view_lesson.php"]
    end

    S_PAGES --> GAME
    GAME --> CHAR
    GAME --> LEARN

    %% ═══════════════════════════════════════
    %% LAYER 8 — Teacher Pages
    %% ═══════════════════════════════════════
    subgraph T_PAGES["👩🏫 Teacher Console · navigation/teacher/"]
        direction LR
        T1["dashboard.php"]
        T2["lessons.php<br/>create · edit · delete"]
        T3["vocabulary.php"]
        T4["vocabworld.php"]
        T5["students.php"]
    end

    CORE --> T_PAGES

    %% ═══════════════════════════════════════
    %% LAYER 9 — Admin Pages
    %% ═══════════════════════════════════════
    subgraph A_PAGES["🔑 Admin Console · navigation/admin/"]
        direction LR
        A1["dashboard.php"]
        A2["user-management.php"]
        A3["analytics.php"]
        A4["audit-logs.php"]
    end

    CORE --> A_PAGES

    %% ═══════════════════════════════════════
    %% LAYER 10 — API Endpoints
    %% ═══════════════════════════════════════
    subgraph API["🔌 JSON API Endpoints"]
        direction LR
        API1["admin/api/<br/>dashboard-stats<br/>get_users"]
        API2["teacher/api/<br/>vocabulary_crud<br/>game_access"]
        API3["vocabworld/api/<br/>vocabulary · essence<br/>level_manager"]
        API4["leaderboards/<br/>get_leaderboard"]
        API5["friends/<br/>friends_ajax<br/>crescent_ajax"]
    end

    A_PAGES --> API1
    T_PAGES --> API2
    GAME --> API3
    SOCIAL --> API4
    SOCIAL --> API5

    %% ═══════════════════════════════════════
    %% LAYER 11 — Data Layer
    %% ═══════════════════════════════════════
    subgraph DATA["💾 Data Layer · MySQL 8.0"]
        direction LR
        DB[("school_portal")]
        TBL1[("users")]
        TBL2[("game_progress")]
        TBL3[("character_selections")]
        TBL4[("lessons")]
        TBL5[("vocabulary_words")]
        TBL6[("friendships")]
        TBL7[("notifications")]
        TBL8[("audit_logs")]
        TBL9[("gwa_records")]
    end

    DB --- TBL1
    DB --- TBL2
    DB --- TBL3
    DB --- TBL4
    DB --- TBL5
    DB --- TBL6
    DB --- TBL7
    DB --- TBL8
    DB --- TBL9

    CONFIG --> DB
    LOGGER -->|"Log writes"| DB
    ONBOARD --> DB
    GAME --> DB
    SOCIAL --> DB
    T_PAGES --> DB
    A_PAGES --> DB
    API --> DB
    PMA -.->|"Dev admin"| DB

    %% ═══════════════════════════════════════
    %% LAYER 12 — External Services
    %% ═══════════════════════════════════════
    subgraph EXTERNAL["🌍 External Services"]
        direction LR
        PHPMAILER["📧 PHPMailer<br/>SMTP · OTP Emails"]
        FA_CDN["🎨 Font Awesome<br/>CDN Icons"]
    end

    OTP -->|"SMTP"| PHPMAILER
    BROWSER -.->|"CSS Include"| FA_CDN

    %% ═══════════════════════════════════════
    %% STYLING
    %% ═══════════════════════════════════════
    classDef userNode fill:#818CF8,stroke:#4338CA,stroke-width:2px,color:#fff,font-weight:bold
    classDef browserNode fill:#60A5FA,stroke:#2563EB,stroke-width:2px,color:#fff
    classDef infraNode fill:#06B6D4,stroke:#0E7490,stroke-width:2px,color:#fff
    classDef coreNode fill:#8B5CF6,stroke:#6D28D9,stroke-width:2px,color:#fff
    classDef onboardNode fill:#F472B6,stroke:#DB2777,stroke-width:2px,color:#fff
    classDef sharedNode fill:#C4B5FD,stroke:#7C3AED,stroke-width:1px,color:#1E293B
    classDef studentNode fill:#38BDF8,stroke:#0284C7,stroke-width:2px,color:#fff
    classDef socialNode fill:#A78BFA,stroke:#7C3AED,stroke-width:2px,color:#fff
    classDef gameNode fill:#4ADE80,stroke:#16A34A,stroke-width:2px,color:#fff
    classDef teacherNode fill:#FB923C,stroke:#EA580C,stroke-width:2px,color:#fff
    classDef adminNode fill:#F87171,stroke:#DC2626,stroke-width:2px,color:#fff
    classDef apiNode fill:#2DD4BF,stroke:#0D9488,stroke-width:2px,color:#fff
    classDef dbNode fill:#FBBF24,stroke:#D97706,stroke-width:2px,color:#1E293B
    classDef externalNode fill:#34D399,stroke:#059669,stroke-width:2px,color:#fff
    classDef toolNode fill:#94A3B8,stroke:#64748B,stroke-width:2px,color:#fff

    class STU,TCH,ADM userNode
    class BROWSER browserNode
    class APACHE,HTACCESS infraNode
    class ENTRY,ENV,CONFIG,LOGGER,GWA,GREETING coreNode
    class LOGIN,REGISTER,LOGOUT,OTP onboardNode
    class S_LOADER,S_SIDEBAR,S_NAV,S_MISC sharedNode
    class SP1,SP2,SP3,SP4,SP5 studentNode
    class SO1,SO2,SO3,SO4,SO5 socialNode
    class G1,G2,G3,G4,G5,C1,C2,C3,C4,C5,L1,L2,L3,L4 gameNode
    class T1,T2,T3,T4,T5 teacherNode
    class A1,A2,A3,A4 adminNode
    class API1,API2,API3,API4,API5 apiNode
    class DB,TBL1,TBL2,TBL3,TBL4,TBL5,TBL6,TBL7,TBL8,TBL9 dbNode
    class PHPMAILER,FA_CDN externalNode
    class PMA toolNode
```
