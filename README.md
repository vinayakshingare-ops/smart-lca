<div align="center">

<img src="./assets/logo.svg" alt="SmartLCA Mine Logo" width="100%" />

<br/><br/>

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%20API-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Gemini AI](https://img.shields.io/badge/Gemini%20AI-Waste%20Scanner-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/Maps-flutter__map%20%2F%20OSM-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)

</div>

---

## Overview

**SmartLCA Mine** is a cross-platform environmental intelligence and sustainability application built with **Flutter (`lib/`)**, a **Node.js/Express backend (`backend/`)**, **Firebase Firestore**, **Gemini AI**, and **OpenStreetMap (`flutter_map` + `latlong2`)**. It brings together satellite mining monitoring, AI-assisted waste classification, bilingual localization (English & Hindi), and an EcoCoins sustainability marketplace.

### Key Features

- **Satellite Mining Monitoring (NDVI)**: Tracks vegetation health indices via the Express backend NDVI endpoints (`backend/index.js`).
- **AI Product Waste Scanner**: Uses `google_generative_ai` (Gemini) to classify waste/products and suggest sustainable alternatives.
- **Interactive Recycling Hub Map**: Maps 20+ Pune recycling centers using `flutter_map`, `latlong2`, and Esri/OpenStreetMap tiles.
- **Eco-Friendly Marketplace & Gamification**: Rewards verified sustainable actions with EcoCoins and interactive charts (`fl_chart`).
- **Bilingual Support**: English and Hindi localization configured via `l10n.yaml` and `lib/l10n/`.

---

## Multi-Tier System Architecture Diagram

```mermaid
flowchart LR
    App["Flutter Client\n(lib/screens · providers · l10n EN/HI)"] --> Map["OpenStreetMap / Esri\n(flutter_map + latlong2)"]
    App --> AI["Gemini AI\n(google_generative_ai)"]
    App --> API["Node.js / Express Backend\n(backend/index.js)"]
    App --> FB[("Firebase Firestore\nUsers · Products · EcoCoins")]
```

## Core Workflow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant F as Flutter App
    participant G as Gemini AI
    participant E as Express NDVI API
    U->>F: Scan Product / Open Satellite Monitor
    F->>G: Classify Material & Eco-Alternatives
    G-->>F: Sustainability Score & Tips
    F->>E: Request NDVI Vegetation Metrics
    E-->>F: Zone Health Data + Chart Telemetry
    F-->>U: Display Recycling Map & Award EcoCoins
```

---

## Project Structure

```text
smart-lca/
├── assets/
│   └── logo.svg
├── lib/
│   ├── l10n/           # English & Hindi ARB localization files
│   ├── models/         # Data models
│   ├── providers/      # Provider state management
│   ├── screens/        # App screens (scanner, map, NDVI, marketplace)
│   ├── services/       # Gemini, Firebase & API services
│   ├── utils/
│   ├── widgets/
│   └── main.dart
├── backend/
│   ├── index.js        # Express REST & NDVI API server
│   └── package.json
├── test/
├── pubspec.yaml
└── README.md
```

---

## Quick Start

### 1. Start the Express Backend
```bash
cd backend
npm install
node index.js
```

### 2. Run the Flutter App
```bash
flutter pub get
flutter run
```

*(Ensure `flutterfire configure` is completed for Firebase Firestore integration.)*

---

## Reference Links

- [Flutter Documentation](https://docs.flutter.dev/)
- [Google Generative AI (`google_generative_ai`) Package](https://pub.dev/packages/google_generative_ai)
- [flutter_map & OpenStreetMap Documentation](https://docs.fleaflet.dev/)
- [Express.js Documentation](https://expressjs.com/)
- [Firebase for Flutter](https://firebase.google.com/docs/flutter/setup)

---

## Author

**Vinayak Shingare** — 3rd Year BCA @ MIT ACSC, Alandi, Pune  
[GitHub](https://github.com/vinayakshingare-ops) · [LinkedIn](https://www.linkedin.com/in/vinayak-shingare-25b922339)
