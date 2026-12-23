# 🏥 Hospital System BD (HSBD)

### A C-Based Hospital Management & AI Health Assistance System

Hospital System BD (HSBD) is a group-based C programming project developed to provide an integrated hospital management experience. It combines hospital services, patient and doctor management, blood bank services, emergency assistance, hospital discovery, and AI-powered health information.

---

## 📌 Project Overview

Hospital System BD is designed to connect different healthcare-related services through a single console-based application.

The project is developed using the C programming language and follows a modular structure where three team members independently develop different modules.

It also includes an AI Health Assistant powered by a locally running language model through `llama.cpp`.

## ✨ Key Features

### 🔐 1. Admin & Hospital Management
- Admin Login
- Hospital Login
- Hospital Information Management
- Blood Donor Management
- Blood Bank Management

### 🧑‍⚕️ 2. Patient & Doctor Management
- Patient Registration and Login
- Doctor Login
- Patient Information Management
- Doctor Information Management
- AI Health Assistant

### 🚨 3. Emergency & Hospital Search
- Emergency Assistance
- Find the Best Hospital
- District-Based Hospital Search
- Location-Based Hospital Search
- Search Blood Banks
- Search Blood Donors

### 🤖 4. AI Health Assistant
- Local AI Model Integration
- Health-Related Question Answering
- English Language Support
- AI-Generated Educational Health Information
- Local Inference Through llama.cpp

**Note:** The AI assistant provides general educational information and does not replace professional medical advice or diagnosis.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| C Programming | Core Application |
| Code::Blocks | Development Environment |
| GCC / MinGW | Compilation |
| File Handling | Data Storage |
| Structures | Data Management |
| Modular Programming | Project Organization |
| llama.cpp | Local AI Integration |
| GGUF | AI Model Format |

---

## 🏗️ Project Architecture

The project follows a modular architecture with three separate member modules.

```text
Hospital-System-BD/
│
├── main.c
├── common.h
├── HSBD_CodeBlocks.cbp
│
├── Member1/
│   ├── member1.c
│   └── member1.h
│
├── Member2/
│   ├── member2.c
│   └── member2.h
│
├── Member3/
│   ├── member3.c
│   └── member3.h
│
├── AI_TinyLlama/
│   ├── llama-cli.exe
│   └── models/
│
├── legacy_data_backup/
│
├── run.bat
└── README.md
```

### Module Distribution

| Module | Responsibilities |
|---|---|
| Main Module | Shared Data Structures, Utilities, Database Operations |
| Member 1 | Admin, Hospital, Blood Donor & Blood Bank |
| Member 2 | Patient, Doctor & AI Health Assistant |
| Member 3 | Emergency, Hospital Finder & Blood Search |

**Architecture:** The application contains exactly one `main()` function in `main.c`. All member modules are compiled as separate source files.

---

## 🤖 AI Integration

The project integrates a locally running AI Health Assistant using `llama.cpp`.

Main capabilities:
- Local model inference.
- Health-related question answering.
- AI-generated responses.
- No fixed or rule-based health answer fallback.

The project uses the `AI_TinyLlama` directory for its existing AI runtime and model paths.

**Important:** Download and place the compatible GGUF model in the configured models directory before using the AI feature.

---

## ⚙️ Installation & Setup

### Requirements
- Windows Operating System
- Code::Blocks IDE
- MinGW GCC Compiler
- Python (for automated acceptance tests)
- Compatible GGUF AI Model (for AI features)

### Step 1: Clone Repository

```bash
git clone https://github.com/SamiCSs-alt/Hospital-System-BD
```

### Step 2: Open Project

Open:

```text
HSBD_CodeBlocks.cbp
```

using Code::Blocks.

### Step 3: Build Project

Go to:

```text
Build → Clean
Build → Rebuild
```

### Step 4: Run Application

Press:

```text
F9
```

Alternatively, run:

```bash
run.bat
```

### Alternative GCC Compilation

```bash
gcc -std=c99 -Wall -Wextra -Wpedantic main.c Member1/member1.c Member2/member2.c Member3/member3.c -lm -o HSBD.exe
```

Run:

```bash
HSBD.exe
```

---

## 🔑 Demo Login Credentials

### Admin Account

| Field | Credential |
|---|---|
| Admin ID | HSBD-ADMIN |
| Password | HSBD@2026 |

### Hospital Account

| Field | Credential |
|---|---|
| Hospital IDs | 1–20 |
| Password | Hosp@2026 |

### Doctor Account

| Field | Credential |
|---|---|
| Doctor IDs | HSBD-DOC-001 to HSBD-DOC-020 |
| Password | Doc@2026 |

### Blood Bank Account

| Field | Credential |
|---|---|
| Blood Bank IDs | 1–20 |
| Password | Bank@2026 |

### Patient Account

| Field | Credential |
|---|---|
| Phone | 01830000001–01830000020 |
| PIN | 2468 |

**Security Notice:** These are demonstration credentials. The project uses MD5 hashing for course requirements; MD5 is not suitable for production authentication.

---

## 🗄️ Database & Sample Data

The project uses file-based data storage through `.dat` files.

The demo database includes:

- 20 Hospitals
- 20 Doctors
- 20 Blood Donors
- 20 Blood Banks
- 20 Patients

Sample hospital data covers multiple districts in Bangladesh.

All generated records are fictional demonstration data.

---

## 🧪 Testing

The project includes an automated acceptance testing system.

Run:

```bash
python run_full_acceptance_tests.py
```

The acceptance suite contains 60 scripted flows, including navigation and district-locality regression tests.

---

## 🗺️ Hospital Search Logic

The hospital search system includes:

- Selected-district hospital search.
- Nearby hospital search within 60 km.
- Location-based hospital discovery.
- Specialization-based hospital filtering.
- Referral hospital selection.

If suitable hospital data is unavailable, the system reports that no matching hospital data was found.

---

## 👥 Team Contributions

This is a collaborative group project developed through three independent member modules.

| Team Module | Contribution |
|---|---|
| Member 1 | Admin, Hospital & Blood Bank Management |
| Member 2 | Patient, Doctor & AI Health Assistant |
| Member 3 | Emergency & Hospital Search |

---

## ⚠️ Disclaimer

This project is developed for educational purposes.

- All hospital and patient records are fictional demo data.
- AI-generated health information may be inaccurate.
- The system does not provide professional diagnosis or prescriptions.
- Do not use demonstration contact information for real emergencies.
- For emergencies in Bangladesh, contact the official emergency service at **999**.

---

## 🎯 Project Goals

- Apply structured programming concepts in C.
- Develop a modular and maintainable application.
- Implement file-based database operations.
- Integrate local AI capabilities.
- Build practical problem-solving skills through teamwork.

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ Star on GitHub.

Your feedback and suggestions are welcome!

---

**Developed as a Group Project**

**Project Name:** Hospital System BD (HSBD)

**Language:** C Programming

**Development Environment:** Code::Blocks
