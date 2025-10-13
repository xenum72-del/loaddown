# Encounter Ledger PWA

A privacy-first Progressive Web App for logging and analyzing social interactions with friends.

## Features

- **Offline-First**: All data stored locally in IndexedDB
- **Privacy-Focused**: No backend, no tracking, your data stays on your device
- **PWA-Ready**: Installable on mobile and desktop
- **Friend Scoring**: Algorithm to rank friendships based on multiple factors
- **Rich Analytics**: Charts and insights about your social interactions
- **Export/Import**: Backup and restore your data

## Tech Stack

- **Frontend**: React + Vite + TypeScript
- **Database**: Dexie.js (IndexedDB wrapper)  
- **Styling**: Tailwind CSS
- **PWA**: vite-plugin-pwa with Workbox
- **Date Handling**: Day.js

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

# 🔥 Encounter Ledger PWA

> **Your Legendary Sex Life Dashboard** - A privacy-first Progressive Web App for logging, tracking, and celebrating your intimate social encounters with complete discretion and exciting analytics.

[![Privacy First](https://img.shields.io/badge/Privacy-First-green)](/) [![Offline Capable](https://img.shields.io/badge/Offline-Capable-blue)](/) [![PWA Ready](https://img.shields.io/badge/PWA-Ready-purple)](/)

## 🎯 Overview

Encounter Ledger is a **privacy-obsessed**, **offline-first** Progressive Web App designed for adults who want to track, analyze, and celebrate their intimate encounters with complete discretion. Think of it as your personal relationship CRM with exciting analytics, gamification, and zero privacy concerns.

### 🔥 **Core Philosophy**
- **Privacy by Design**: Your data never leaves your device
- **Offline-First**: Works completely without internet
- **Sex-Positive**: Celebrates intimate relationships with engaging, non-judgmental interface
- **Gamified Experience**: Transform tracking into an exciting personal dashboard

---

## ✨ Key Features

### 🏠 **Core Functionality**

#### 👥 **Friend Management**
- **Comprehensive Profiles**: Name, photos, social media, occupation, demographics
- **Health Tracking**: PrEP status, STI testing, safety preferences
- **Hosting Capabilities**: Track who can host encounters
- **Smart Search**: Quick friend lookup and filtering
- **Full Editing**: Update any friend details anytime

#### 🍆 **Encounter Logging**
- **Rich Details**: Date, duration, rating, location, participants
- **Activity Tracking**: Comprehensive list of gay sexual activities
- **Payment Integration**: Track financial exchanges with currency conversion
- **Beneficiary Tracking**: Who got the most pleasure (you/them/both)
- **Kinkiness Scale**: Rate adventure level (1-5)
- **Safety Logging**: Condom usage, PrEP status
- **Photo Memories**: Add encounter photos
- **Tag System**: Custom tags for easy filtering

#### 📊 **Legendary Analytics Dashboard**
- **🔥 Your Legendary Sex Life**: Exciting personal statistics with attitude
- **🏆 Top 10 Performers**: Your best relationships ranked by custom algorithm
- **🆕 Newest Additions**: Last 10 friends added chronologically
- **⭐ Performance Ratings**: Colorful bar charts showing encounter quality distribution
- **😈 Pleasure Distribution**: Who got the most satisfaction
- **💰 Money Moves**: Financial tracking with personality ("You MADE $X - worth every penny!")
- **🔥 Recent Conquests**: Weekly/monthly activity with encouraging messaging

#### � **Security & Privacy Protection**
- **PIN Lock**: 4+ digit PIN protection for app access
- **Biometric Authentication**: Face ID, Touch ID, fingerprint support
- **Auto-Lock Timer**: Configurable inactivity timeout (1min - 1hour)
- **Instant Lock**: Quick protection button when needed
- **Session Management**: Secure temporary unlock state
- **Local Security Model**: All authentication happens on-device

#### �📱 **Timeline & History**
- **Chronological View**: All encounters in reverse chronological order
- **Advanced Filtering**: By date, rating, participants, beneficiary, payment status
- **Search Functionality**: Find specific encounters quickly
- **Edit Capabilities**: Modify any encounter details
- **Photo Gallery**: Visual timeline of memories

#### ⚙️ **Settings & Customization**
- **Scoring Algorithm**: Customize friend ranking weights (frequency, recency, quality, mutuality)
- **Activity Management**: Add custom sexual activities to the predefined list
- **Theme Support**: Light/dark mode toggle
- **Privacy Controls**: Data export/import, complete data clearing

---

## 🛡️ Privacy & Security

### 🔐 **Zero Data Collection**
- **No Backend**: Absolutely no server communication for core functionality
- **No Tracking**: No analytics, telemetry, or user behavior monitoring
- **No Accounts**: No registration, login, or user identification
- **No Network**: Core app works 100% offline

### 🏠 **Local-Only Storage**
- **IndexedDB**: All data stored in browser's secure local database
- **Device-Bound**: Data never leaves your device
- **Encryption Ready**: Export functionality supports encrypted backups
- **Manual Control**: You decide what data to keep, export, or delete

### 🚨 **Data Management**
- **Full Export**: Download complete data as JSON/CSV
- **Secure Import**: Restore from backup files
- **Complete Wipe**: Nuclear option to delete everything
- **Version Control**: Automatic backup prompts before major changes

---

## 🎮 Workflow Examples

### � **Security Setup Workflow**

1. **🔐 Set PIN**: Go to Settings → Security & Privacy → Set PIN
2. **📱 Enable Biometrics**: Toggle biometric authentication for quick access
3. **⏱️ Configure Auto-Lock**: Choose inactivity timeout (recommended: 5-15 minutes)
4. **🔒 Test Lock**: Use "Lock App Now" button to verify security works
5. **✅ Verify Unlock**: Test PIN and biometric unlock methods

### �📱 **Daily Usage Workflow**

1. **🔍 Quick Add**: Log new encounter in under 60 seconds
2. **📊 Check Stats**: View your legendary dashboard for motivation
3. **👥 Browse Friends**: See who you haven't connected with recently
4. **🏆 Track Progress**: Watch your friend rankings evolve

### 🎯 **Friend Scoring Algorithm**

**Dynamic ranking based on 4 weighted factors:**

```
Final Score = (0.35 × Frequency) + (0.25 × Recency) + (0.30 × Quality) + (0.10 × Mutuality)
```

- **🔄 Frequency**: How often you meet (encounters per month)
- **📅 Recency**: How recently you last met (decay over time)  
- **⭐ Quality**: Average encounter rating (1-5 stars)
- **🤝 Mutuality**: Balance of who benefits (rewards mutual pleasure)

*Weights are fully customizable in Settings*

### 💰 **Payment Tracking Workflow**

1. **💳 Log Payment**: Record amount, method, currency, type
2. **🔄 Auto-Convert**: Automatic USD conversion for analytics
3. **📊 Track Trends**: See earning/spending patterns
4. **🎯 Net Analysis**: Profit vs investment with attitude

### 🔒 **Privacy-First Workflow**

1. **📱 Install**: Add to home screen like any app
2. **✈️ Go Offline**: Airplane mode, still works perfectly
3. **💾 Regular Backups**: Export encrypted backups monthly
4. **🧹 Clean Slate**: Wipe data anytime, no recovery possible

---

## 🛠️ Tech Stack & Architecture

### **Frontend Framework**
- **⚛️ React 18**: Latest React with hooks and concurrent features
- **🔷 TypeScript**: Full type safety and developer experience
- **⚡ Vite**: Lightning-fast build tool and dev server
- **🎨 Tailwind CSS**: Utility-first styling with custom theme

### **Data & Storage**
- **🗄️ Dexie.js**: Powerful IndexedDB wrapper with TypeScript support
- **📦 Local-First**: Zero external dependencies for data
- **🔄 Real-time**: Live updates across all components
- **📊 Computed Analytics**: Real-time statistics calculation

### **PWA Features**
- **📱 vite-plugin-pwa**: Full Progressive Web App capabilities
- **⚙️ Workbox**: Service worker for offline functionality
- **🏠 App-like**: Install on mobile/desktop home screens
- **🔄 Auto-updates**: Seamless app updates with user notification

### **Developer Experience**
- **🔍 ESLint**: Code quality and consistency
- **🎯 TypeScript**: Complete type safety
- **🔥 Hot Reload**: Instant development feedback
- **📱 Mobile-First**: Responsive design from the ground up

---

## 🚀 Getting Started

### **Prerequisites**
- Node.js 18+ (LTS recommended)
- npm or yarn package manager
- Modern browser (Chrome, Firefox, Safari, Edge)

### **Development Setup**

```bash
# Clone the repository
git clone <repository-url>
cd encounter-ledger

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### **PWA Installation**
1. **🌐 Visit**: Open the app in your mobile browser
2. **➕ Install**: Look for "Add to Home Screen" prompt
3. **📱 Launch**: Open from home screen like native app
4. **✈️ Offline**: Works perfectly without internet

---

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── TestRunner.tsx   # Comprehensive test interface
│   └── ...
├── db/                  # Database layer
│   ├── schema.ts        # Dexie schema & models
│   └── index.ts         # Database instance
├── hooks/               # Custom React hooks
│   └── useDatabase.ts   # Database integration hooks  
├── pages/               # Main application pages
│   ├── Dashboard.tsx    # Overview and quick stats
│   ├── AddEncounter.tsx # New encounter form
│   ├── Timeline.tsx     # Encounter history
│   ├── Friends.tsx      # Friend management
│   ├── Analytics.tsx    # Legendary sex life dashboard
│   └── Settings.tsx     # Configuration and data management
├── tests/               # Testing utilities
│   └── dataIntegrityTests.ts  # Comprehensive test suite
├── utils/               # Utility functions
│   └── scoring.ts       # Friend ranking algorithm
└── styles/              # Global styles and themes
```

---

## 🧪 Testing & Quality Assurance

### **Comprehensive Test Suite**

The app includes a powerful testing framework accessible via **Settings → Run Tests**:

#### **🔬 Data Integrity Tests**
- **✅ CRUD Operations**: Create, read, update, delete for all entities
- **🔄 Data Preservation**: Ensures data survives operations correctly
- **💾 Export/Import**: Validates backup/restore functionality
- **🧹 Clean Slate**: Tests complete data wiping

#### **🎯 Massive Test Dataset Generation**
- **👥 50 Realistic Friends**: Complete profiles with photos, demographics
- **🍆 200 Rich Encounters**: Full details including payments, activities, locations
- **📸 1,800+ Photos**: Realistic photo generation for visual testing
- **💰 Payment Scenarios**: Comprehensive financial data for testing analytics

#### **📊 Test Analytics**
- **Performance Validation**: Ensures app handles large datasets
- **UI Stress Testing**: Verifies interface with realistic data volumes
- **Algorithm Testing**: Validates friend scoring with diverse scenarios

---

## 🔄 Data Management

### **📤 Export Options**
- **JSON Format**: Complete data with full fidelity
- **CSV Format**: Spreadsheet-compatible for external analysis
- **Encrypted Backup**: Password-protected export files
- **Selective Export**: Choose specific data types

### **📥 Import Capabilities**
- **Full Restore**: Complete app state restoration
- **Merge Mode**: Add to existing data without overwriting
- **Validation**: Ensures imported data integrity
- **Migration Support**: Handles schema updates automatically

### **🗑️ Data Deletion**
- **Granular Control**: Delete individual encounters or friends
- **Bulk Operations**: Mass deletion with confirmation
- **Nuclear Option**: Complete data wipe with multiple confirmations
- **No Recovery**: Deleted data is permanently gone (privacy feature)

---

## 🎨 User Experience Design

### **🌈 Visual Design**
- **Exciting Aesthetics**: Gradients, animations, engaging colors
- **Sex-Positive**: Celebrates intimacy without shame
- **Gamification**: Achievement-style messaging and progress tracking
- **Responsive**: Perfect on mobile, tablet, and desktop

### **💬 Personality & Messaging**
- **Encouraging**: "You're clearly popular!", "Amazing in bed!"
- **Playful**: "Your legendary sex life", "Money moves", "Hot streak!"
- **Confident**: No questioning language, assertive and positive
- **Personal**: "You MADE $X", "Your conquests", "Your projects"

### **🎯 Accessibility**
- **Keyboard Navigation**: Full app usable without mouse
- **Screen Readers**: ARIA labels and semantic HTML
- **High Contrast**: Works in light/dark modes
- **Large Touch Targets**: Mobile-optimized interaction areas

---

## 🔐 Security Considerations

### **🛡️ App Protection Features**
- **PIN Lock**: Set 4+ digit PIN to protect app access
- **Biometric Authentication**: Face ID, Touch ID, or fingerprint unlock
- **Auto-Lock Timer**: Automatically lock after inactivity (1min - 1hour)
- **Session Management**: Secure session tokens with automatic expiration
- **Lock Now Button**: Instantly lock app for quick protection

### **🔐 Client-Side Security** 
- **Web Crypto API**: SHA-256 PIN hashing with salt for secure storage
- **WebAuthn Support**: Modern biometric authentication standards
- **No Sensitive Transmission**: Data never leaves device
- **Browser Security**: Relies on browser's security model
- **Local Encryption**: Export files can be password-protected
- **Memory Safety**: TypeScript prevents common vulnerabilities

### **🔒 Privacy Protection**
- **No Analytics**: Zero telemetry or tracking
- **No Fingerprinting**: No device identification attempts
- **No External Resources**: Self-contained application
- **Incognito Friendly**: Works in private browsing modes
- **Local Security Model**: All authentication happens client-side

### **⚠️ User Responsibility**
- **Device Security**: Users must secure their devices
- **Backup Security**: Users control backup encryption
- **Sharing Risks**: Users decide what to share/export
- **Legal Compliance**: Users ensure legal compliance in their jurisdiction

---

## 🚀 Deployment & Hosting

### **📦 Build Process**
```bash
# Production build
npm run build

# Generates optimized static files in dist/
# Ready for any static hosting service
```

### **🌐 Hosting Options**
- **Static Hosting**: Netlify, Vercel, GitHub Pages
- **CDN Deployment**: CloudFlare Pages, AWS S3 + CloudFront
- **Self-Hosting**: Any web server (Apache, Nginx)
- **Local Hosting**: Run locally for ultimate privacy

### **⚡ Performance**
- **Fast Loading**: Optimized bundle size and loading
- **Offline Capable**: Works without internet after first load
- **Progressive Enhancement**: Core features work on any device
- **Caching Strategy**: Aggressive caching for repeat visits

---

## 📱 Browser Support

### **✅ Fully Supported**
- Chrome/Chromium 90+
- Firefox 90+  
- Safari 14+
- Edge 90+

### **📱 Mobile Support**
- iOS Safari 14+
- Android Chrome 90+
- Samsung Internet 15+
- Mobile Firefox 90+

### **🔧 Required Features**
- IndexedDB support
- Service Worker support
- ES2020 JavaScript features
- CSS Grid and Flexbox

---

## 🤝 Contributing

### **🔧 Development Guidelines**
- **TypeScript**: All new code must be fully typed
- **Privacy First**: No features that compromise user privacy
- **Offline First**: Core features must work offline
- **Mobile First**: Responsive design is mandatory

### **🧪 Testing Requirements**
- **Data Integrity**: All CRUD operations must be tested
- **UI Testing**: Visual regression testing recommended
- **Performance**: Large dataset testing required
- **Privacy**: No external network calls for core features

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## ⚠️ Disclaimer

**For Adults Only**: This application is designed for consenting adults to track intimate relationships. Users are responsible for:

- **Legal Compliance**: Ensuring use complies with local laws
- **Consent**: Only logging consensual encounters
- **Privacy**: Protecting their own and others' privacy
- **Data Security**: Securing their devices and backups
- **Responsible Use**: Using the app ethically and safely

**No Warranty**: This software is provided "as-is" without any warranties. Users assume all risks.

---

**🔥 Ready to track your legendary sex life? Install the app and start celebrating your intimate adventures with complete privacy and exciting analytics!**
