# Scoto HR Mobile Client

An enterprise-grade, high-performance, type-safe cross-platform mobile client engineered for the **Scoto HR / Precot ERP** ecosystem.

Built using **React Native**, **TypeScript**, and a fully modular offline-first architecture, this mobile platform is optimized to manage:

* High-volume industrial personnel datasets
* Real-time attendance workflows
* Background synchronization pipelines
* Enterprise dashboard rendering
* Large-scale offline persistence
* Stable 60 FPS UI rendering performance

The architecture is specifically designed for scalable enterprise workforce management systems operating across distributed industrial environments.

---

# 🏗️ Core Architectural Blueprint

The application follows a strict feature-driven modular architecture combined with reusable atomic UI layers to maximize:

* scalability
* maintainability
* rendering performance
* code isolation
* developer productivity
* enterprise extensibility

```text id="d3u4l8"
src/
├── app/
│
│   ├── navigation/
│   │   # Type-safe routing matrices
│   │   # and authentication state guards
│   │
│   └── providers/
│       # Global wrappers
│       # (Redux, QueryClient, ThemeProvider)
│
├── components/
│   # Shared atomic UI primitives
│   │
│   ├── ui/
│   │   # Reusable base tokens
│   │   # (Buttons, Inputs, Badges)
│   │
│   ├── layouts/
│   │   # Safe area containers
│   │   # keyboard avoiding views
│   │
│   └── feedback/
│       # Shimmer skeletons
│       # toast notifications
│       # loading portals
│
├── config/
│   # Environment profiles
│   # typography tokens
│   │
│   └── theme/
│       # Design token system
│       # and global palettes
│
├── database/
│   # Offline local persistence layer
│   │
│   ├── models/
│   │   # WatermelonDB schema mapping definitions
│   │
│   └── sync.ts
│       # Delta synchronization state machine
│
├── modules/
│   # Context-isolated product features
│   │
│   ├── auth/
│   │   # Tenant onboarding
│   │   # sign-up and session workflows
│   │
│   ├── hr/
│   │   # Employee directories
│   │   # profiles and hierarchy maps
│   │
│   ├── attendance/
│   │   # Clock-in pipelines
│   │   # and timesheet registers
│   │
│   └── leave/
│       # Time-off request engines
│       # and balance tracking
```

---

# 🛠️ Integrated Mobile Tech Stack

## State Architecture

Global application state is managed using:

* **Redux Toolkit**
* **react-native-mmkv**

This combination enables ultra-fast native C++ synchronous storage access for:

* session persistence
* auth token caching
* lightweight local state hydration

---

## Server State & Data Fetching

The platform utilizes **TanStack React Query v5** for:

* automatic cache synchronization
* mutation rollback handling
* background re-fetching
* offline request queuing
* optimistic UI state updates

This ensures resilient mobile network behavior under unstable connectivity conditions.

---

## Network Interceptor Pipeline

A centralized Axios networking layer is pre-configured for:

* automatic JWT token injection
* global API error handling
* request retry orchestration
* response normalization
* automatic `camelCase` parsing

across all backend communications.

---

## Virtualized Performance Rendering

Enterprise-scale datasets are rendered using:

* `@shopify/flash-list`

This enables highly optimized memory recycling and smooth rendering performance while displaying:

* employee directories
* attendance records
* enterprise dashboards
* infinite scrolling datasets

---

## Local Offline Storage Engine

Offline persistence is powered by:

* **WatermelonDB**
* Native JSI bindings

allowing lightning-fast query execution and scalable local filtering across large workforce datasets without blocking the UI thread.

---

# 🚀 Local Machine Quickstart Sequence

## 1. Install Node Dependencies

Ensure your React Native CLI environment is fully configured, then install the dependency matrix.

```bash id="8d39zc"
npm install
```

---

## 2. Install iOS CocoaPods (macOS Only)

Install native iOS dependency bindings through CocoaPods.

```bash id="wz8yx3"
cd ios && pod install && cd ..
```

---

## 3. Initialize Metro Bundler

Boot the Metro development server with cache invalidation enabled.

```bash id="m7v1x0"
npx react-native start --clear-cache
```

---

## 4. Compile and Run the Target Application

### Android Execution

```bash id="ttzv9e"
npm run android
```

### iOS Execution

```bash id="q7y4r2"
npm run ios
```

---

# 🔍 Code Validation & Typing Quality

Run a full TypeScript compilation validation pass to detect:

* type mismatches
* invalid navigation contracts
* broken module imports
* incorrect prop interfaces
* theme token violations
* unresolved path aliases

```bash id="d9c0lm"
npm run typescript
```

This internally executes:

```bash id="4m7f2x"
tsc --noEmit
```

to ensure strict type safety before deployment.

---

# ⚡ Mobile Technology Stack

| Layer                  | Technology              |
| ---------------------- | ----------------------- |
| Mobile Framework       | React Native            |
| Language               | TypeScript              |
| State Management       | Redux Toolkit           |
| Persistent Storage     | react-native-mmkv       |
| Server State           | TanStack React Query v5 |
| Networking Layer       | Axios                   |
| Offline Database       | WatermelonDB            |
| High-Performance Lists | @shopify/flash-list     |
| Navigation             | React Navigation        |
| Build Tooling          | Metro Bundler           |
| Native Runtime         | JSI                     |

---

# 🔐 Enterprise Mobile Design Goals

The mobile client architecture is designed to support:

* Enterprise HRMS ecosystems
* ERP workforce operations
* Large-scale employee datasets
* Offline-first industrial environments
* High-concurrency sync pipelines
* Type-safe frontend scaling
* Future modular feature expansion

while maintaining production-grade rendering performance and long-term maintainability standards.
