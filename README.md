#  VoiceNav: AI-Powered Transit for the Visually Impaired

[![Built with Gemini](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-blue?logo=google-gemini)](https://deepmind.google/technologies/gemini/)
[![Framework-ReactNative](https://img.shields.io/badge/Framework-React%20Native-61DAFB?logo=react)](https://reactnative.dev/)
[![SDG-10](https://img.shields.io/badge/SDG-10.2%20Inclusion-orange)](https://sdgs.un.org/goals/goal10)

**VoiceNav** is a mobile application that leverages **Gemini Vision AI** to provide real-time, voice-guided navigation for Malaysia's visually impaired community, enabling independent use of public transport.

---

##  1. Author

- **Alyas** — Solo developer: core development, AI integration, UI implementation, and documentation.

---

##  2. Project Overview

###  Problem Statement
Blind Malaysians face significant barriers when using public transport, often resulting in limited access to education and employment. Navigating bus stops and identifying the correct transit vehicle remains a dangerous and stressful task without real-time assistance.



###  SDG Alignment
- **SDG 10.2 (Primary):** Empowering social and economic inclusion for persons with disabilities.
- **SDG 4.5:** Ensuring equal access to education for vulnerable persons.
- **SDG 11.2:** Providing safe, accessible transport systems for all.

###  The Solution
VoiceNav uses **Gemini Vision AI** and **Google Cloud Vision OCR** to identify buses, obstacles, and landmarks. The app translates visual data into immediate voice and haptic feedback, allowing users to travel safely and independently.

---

##  3. Key Features
- **AI Bus Identification:** Real-time recognition of bus numbers and routes using Gemini 2.5 Flash.
- **Live Movement Alerts:** Tracking bus arrivals and GPS movements with voice notifications.
- **Trip Planning & Safety:** Smart route suggestions between destinations with emergency features.
- **Hands-Free Control:** Simple mic features and gesture-based navigation (swipes and double-taps).
- **Voice Command Bus Selection:** Interrupt announcements by saying route numbers (e.g., "581").
- **Haptic Feedback:** Vibration alerts for safety and directional guidance.

---

##  4. Overview of Technologies

### **Google Technologies**
- **Google Gemini 2.5 Flash API:** Computer vision for real-time scene analysis.
- **Google Maps/Location:** GPS positioning for nearby route detection.
- **Google Cloud Vision:** OCR for reading signage and bus numbers.

### **Supporting Tools**
- **Frontend:** React Native with Expo (TypeScript).
- **Navigation:** Expo Router & PanResponder.
- **Voice Engine:** Expo Speech (TTS) & Web Speech API.
- **Transit Data:** RapidKL API Integration (Mock/Simulated).

---

##  5. Implementation & Workflow

### System Architecture
The application acts as a bridge between the physical world and AI processing, turning visual inputs into accessible audio outputs.



### Workflow Steps:
1. **Initialize:** Load GPS location and establish API connections.
2. **Navigation Options:**
   - **Double-tap:** Quick bus tracking with voice commands (e.g., "Where is bus 581?")
   - **Swipe left:** Activate camera for AI-powered bus identification
   - **Swipe right:** Open trip planning with route suggestions and safety features
3. **Analysis:** Gemini Vision identifies approaching buses and obstacles in real-time.
4. **Feedback:** System announces bus status, routes, and safety alerts via Text-to-Speech (TTS).



---

##  6. Challenges Faced
- **Ambient Noise:** Filtering background traffic sounds to ensure accurate voice recognition.
- **Latency:** Minimizing the delay between camera capture and the AI's audio response for safety.

---

##  7. Installation & Setup

Follow these simple steps to get **VoiceNav** running on your local machine:

| Step | Action | Command / Instruction |
| :--- | :--- | :--- |
| **1** | **Install Node.js** | Download from [nodejs.org](https://nodejs.org). Check version: `node -v` |
| **2** | **Clone Repo** | `git clone https://github.com/Alyas100/voicenav.git` |
| **3** | **Navigate** | `cd voicenav` |
| **4** | **Dependencies** | `npm install` |
| **5** | **Launch** | `npx expo start` |

---

###  Running on your Mobile Device
1.  **Download:** Install the **Expo Go** app from the App Store or Google Play Store.
2.  **Connect:** Ensure your phone and PC are on the **same Wi-Fi network**.
3.  **Scan:** Use your camera (iOS) or Expo Go app (Android) to scan the **QR Code** in your terminal.

---

##  8. Future Roadmap

My vision for the next evolution of VoiceNav includes:

*  **Wearable Integration** *Support for Apple Watch and WearOS to provide haptic vibration alerts directly on the wrist.*
*  **Offline Navigation Mode** *Localized AI processing to ensure safety even in areas with zero internet connectivity.*
*  **Personalized Voice Profiles** *Advanced AI training to recognize the user's specific voice amidst heavy traffic noise.*
*  **Multilingual Support** *Expanding voice guidance to include Bahasa Melayu and other local dialects.*

---

> **Note:** For any issues during installation, please check the [Issues](https://github.com/Alyas100/voicenav/issues) tab.

© 2026 **Alyas**

---

## 9. Tests & Linting

- There is no automated test suite configured yet. Run the project's lint step to check code style and obvious issues:

```bash
npm run lint
```

- Example lint output on this repository showed a few issues (unused variables and unescaped quotes). Fix these before claiming full production readiness.

##  10. Environment Variables

- The app expects the Gemini API key to be provided via Expo config or environment variable:

```bash
# Example (Windows PowerShell)
setx EXPO_PUBLIC_GEMINI_API_KEY "your_gemini_api_key_here"

# or create a .env file (used by scripts/env loader)
EXPO_PUBLIC_GEMINI_API_KEY=your_gemini_api_key_here
```

## 11. Mock Mode (recommended for local development)

To run the app locally without real API keys or to demo features offline, use the built-in mock/simulated services:

- `services/rapidKLService.ts` contains simulated route/arrival data used when real APIs are not configured.
- `services/geminiService.ts` will fall back to text parsing if the AI response cannot be parsed; for full offline demos, stub `analyzeImage` to return sample JSON.

Recommended quick steps for a demo without keys:

1. Remove or comment out calls that require live AI keys (camera -> `analyzeImage`) in your dev flow, or
2. Replace `analyzeImage` implementation temporarily with a function that returns a canned `AnalysisResult` object.

##  12. Demo Assets

Suggested file names and captions (store under `assets/demo/`):

- Demo video (YouTube): [Watch demo video](https://youtu.be/OEIDKjBCY90)

Clickable thumbnail (YouTube):

[![Watch demo video](https://img.youtube.com/vi/OEIDKjBCY90/0.jpg)](https://youtu.be/OEIDKjBCY90)

*Demo video — short demonstration of core flows (use mock responses for public demo).* 

- `assets/demo/home.png` — Home screen (main UI and current location).
- `assets/demo/swipe-left.png` — Camera scanning view (after swipe left).
- `assets/demo/swipe-right.png` — Trip Planning & Safety modal (after swipe right).
- `assets/demo/double-tap.png` — Quick Actions modal (opened by double-tap).

Example markdown to include these images in the README:

```markdown
![Home screen](assets/demo/home.png)
*Home screen — launch and current location.*

![Scanning view](assets/demo/swipe-left.png)
*Scanning view — camera analysis and AI feedback.*

![Trip planning](assets/demo/swipe-right.png)
*Trip planning & safety modal.*

![Quick actions](assets/demo/double-tap.png)
*Quick actions — double-tap flow for voice selection.*
```




