# 🌱 AgriGuide – Smart Farming Assistance Platform

AgriGuide is a mobile-based smart farming assistance application designed to help farmers make informed agricultural decisions. It brings important farming tools and information together in one application, supporting farmers during different stages of cultivation.

The application provides crop recommendations, plant disease detection, weather updates, farming assistance, farm records, and agricultural knowledge resources through a simple and accessible interface.

---

## 📌 Project Overview

Farmers often need information about suitable crops, crop varieties, plant diseases, weather conditions, and farming practices. Finding reliable information for these decisions can require consulting multiple sources.

AgriGuide aims to make this process easier by providing essential farming assistance through a single mobile application.

The application follows a mobile frontend and backend architecture, integrating machine learning models, database services, and external APIs.

## ✨ Key Features

### 1. Crop Recommendation
- Accepts soil nutrient values such as Nitrogen (N), Phosphorus (P), and Potassium (K).
- Uses soil pH and geographical location as inputs.
- Processes the input using a crop recommendation model.
- Displays suitable crop recommendations with suitability scores.
- Provides crop variety recommendations where supported.

### 2. Disease Detection & Solution
- Allows users to upload plant leaf images.
- Performs image quality checks.
- Processes images for disease classification.
- Identifies supported plant diseases.
- Displays relevant disease information and suggested solutions.

### 3. Farm Weather
- Provides weather information using the Open-Meteo API.
- Uses geographical location to retrieve weather information.
- Helps farmers understand local weather conditions.

### 4. Farming Assistant
- Provides a conversational interface for farming-related questions.
- Uses the Gemini API through the FastAPI backend.
- Helps users access farming guidance and information.

### 5. My Farm
- Provides a digital space to maintain farm-related records.
- Helps users organize and review their farming activities.

### 6. Farming Knowledge
- Provides agricultural articles and educational information.
- Supports farmer experience sharing.
- Helps users access useful farming knowledge.

### 🌐 Language Support
AgriGuide supports:
- English
- Marathi

The bilingual interface makes farming information more accessible to users.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Mobile Application | Flutter |
| Programming Language | Dart |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT |
| Secure Token Storage | Flutter Secure Storage |
| Crop Recommendation | Machine Learning – Random Forest |
| Disease Detection | Deep Learning |
| Weather Service | Open-Meteo API |
| Farming Assistant | Gemini API |
| API Communication | REST API |
| Development Tools | VS Code, Android Studio, Swagger |

---

## 🏗️ System Architecture

AgriGuide follows a client-server architecture.

```text
             FARMER
                |
                v
       FLUTTER MOBILE APP
                |
                v
          FASTAPI BACKEND
                |
       +--------+---------+
       |        |         |
       v        v         v
   MACHINE   DATABASE   EXTERNAL
   LEARNING  POSTGRESQL  SERVICES
   MODELS               |
       |                +-- Open-Meteo
       |                +-- Gemini API
       |
       v
  PROCESSING & RESULTS
       |
       v
  FLUTTER MOBILE APP
       |
       v
      FARMER
```

### Architecture Components

**Frontend – Flutter**
- Provides the mobile application interface.
- Handles user interactions and input collection.
- Communicates with backend REST APIs.
- Displays results and farming information.

**Backend – FastAPI**
- Handles API requests.
- Manages authentication and application logic.
- Connects the frontend with the database.
- Integrates machine learning models and external services.

**Database – PostgreSQL**
- Stores application data.
- Supports user accounts and farming-related information.
- Maintains knowledge and farmer experience records.

**Machine Learning Services**
- Process crop recommendation inputs.
- Analyze uploaded plant images for disease classification.

---

## 📂 Project Structure

The project is organized into frontend and backend components.

```text
AgriGuide/
│
├── android/
│
├── assets/
│
├── lib/
│   ├── main.dart
│   ├── screens/
│   ├── services/
│   ├── models/
│   ├── widgets/
│   └── l10n/
│
├── test/
│
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── models/
│   ├── schemas/
│   ├── crop_recommendation/
│   ├── uploads/
│   └── requirements.txt
│
├── pubspec.yaml
└── README.md
```

*Note: This is a representative structure. Update it if your actual repository uses different folder names.*

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the project:

- Flutter SDK
- Dart SDK
- Python 3
- PostgreSQL
- Android Studio or VS Code
- Git
- Android device or emulator

Verify the installations:

```bash
flutter --version
dart --version
python --version
git --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/pallavichougale05-dev/AgriGuide.git
```

Navigate into the project:

```bash
cd AgriGuide
```

### 2. Frontend Setup

Install Flutter dependencies:

```bash
flutter pub get
```

Check the Flutter environment:

```bash
flutter doctor
```

### 3. Backend Setup

Open a new terminal:

```powershell
cd backend
```

Create a Python virtual environment:

```powershell
python -m venv venv
```

Activate the environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Install backend dependencies:

```powershell
pip install -r requirements.txt
```

### 4. Database Configuration

Install and start PostgreSQL.

Create a PostgreSQL database for AgriGuide.

Configure the database connection according to the backend configuration.

Set the required environment variables in PowerShell:

```powershell
$env:AGRIGUIDE_DB_PASSWORD="YOUR_DATABASE_PASSWORD"
$env:AGRIGUIDE_AUTH_SECRET="YOUR_PRIVATE_SECRET"
```

Use your actual database password and a strong private authentication secret.

Do not upload passwords, API keys, authentication secrets, or other credentials to GitHub.

### 5. Start the Backend

From the backend directory:

```powershell
.\venv\Scripts\python.exe -m uvicorn main:app --reload
```

For wireless access from an Android phone on the same Wi-Fi network:

```powershell
.\venv\Scripts\python.exe -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

The backend should be available at:

```text
http://127.0.0.1:8000
```

Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

### 6. Configure the Flutter Backend URL

Update the backend URL in your Flutter API service.

For Android emulator:

```dart
static const String baseUrl = 'http://10.0.2.2:8000';
```

For a physical Android phone using Wi-Fi:

```dart
static const String baseUrl = 'http://YOUR_LAPTOP_WIFI_IP:8000';
```

For example:

```dart
static const String baseUrl = 'http://192.168.1.105:8000';
```

Replace the example IP with your laptop's actual Wi-Fi IPv4 address.

Both devices must be connected to the same Wi-Fi network. Windows Firewall must allow the backend connection on the appropriate private network.

### 7. Run the Flutter Application

Navigate to the project root:

```powershell
cd C:\src\agriguide
```

Install dependencies:

```powershell
flutter pub get
```

Check available devices:

```powershell
flutter devices
```

Run the application:

```powershell
flutter run
```

To select a specific device, use its complete device ID displayed by `flutter devices`:

```powershell
flutter run -d "YOUR_COMPLETE_DEVICE_ID"
```

---

## 🔐 Security Notes

- Never commit database passwords or API keys.
- Keep authentication secrets private.
- Store sensitive authentication tokens securely.
- Restrict backend access to trusted networks during local development.
- Use HTTPS and appropriate production security settings before public deployment.
- Do not expose the development server directly to the public internet.

---

## 🧪 Testing

The application can be tested through the following functional test cases:

| Test Case | Expected Result |
|---|---|
| User Login | Valid credentials authenticate the user |
| Crop Recommendation | Suitable crop suggestions are displayed |
| Disease Detection | Supported leaf images are classified |
| Image Quality Check | Unclear images trigger an appropriate warning |
| Farm Weather | Weather information is retrieved |
| Farming Assistant | Farming-related questions receive responses |
| My Farm | Farming records can be maintained |
| Farming Knowledge | Knowledge resources are displayed |
| Language Selection | English and Marathi interfaces are available |

Actual test results should be documented after testing the application.

---

## 🚧 Limitations

- Disease detection is limited to the classes supported by the trained model.
- Prediction quality depends on input image quality and model performance.
- Weather and assistant features depend on external API availability.
- Internet connectivity is required for online services.
- Recommendations should be treated as decision-support information, not a replacement for expert agricultural advice.
- Local development deployment is not equivalent to a production cloud deployment.

---

## 🚀 Future Scope

Possible improvements include:

- Cloud deployment of the backend.
- Improved crop and variety recommendation models.
- Expansion of the supported disease dataset.
- Better disease classification using real-world field images.
- More regional and location-specific farming recommendations.
- Additional Indian regional languages.
- Offline access to selected farming resources.
- Improved application response time and API performance.
- Integration of additional agricultural information services.

---

## 👩‍💻 Project Team

**Project Name:** AgriGuide – Smart Farming Assistance Platform

**Department:** Data Science Engineering

**Degree:** Bachelor of Technology (B.Tech)

---

## 📚 References

- [Flutter Documentation](https://docs.flutter.dev/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [Open-Meteo API Documentation](https://open-meteo.com/en/docs)
- [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [Food and Agriculture Organization (FAO)](https://www.fao.org/)
- [India Meteorological Department (IMD)](https://mausam.imd.gov.in/)

---

## 📄 License

This project is developed for academic purposes.

A formal open-source license can be added after the project team decides the licensing terms.

---

## ⭐ Acknowledgement

We would like to thank our project guide, faculty members, and everyone who contributed to the development and testing of AgriGuide.

**AgriGuide – Making farming information easier to access and use.** 🌱
