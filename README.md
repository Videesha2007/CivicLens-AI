# CivicLens AI
### AI-Powered Civic Complaint Verification, Duplicate Detection, Department Routing & Tracking

**Hackathon:** EPOCH ZERO 2026 – MIC Club, SNIST  
**Domain:** Smart Cities & Urban Development  
**Problem Statement:** 4.1 – Reported Six Times, Fixed Never  
**Team Name:** Team Cognify

> See it. Report it. Resolve it.

## 1. Problem Statement

A single civic issue, such as a pothole, garbage accumulation, water leakage or broken streetlight, may be reported multiple times through different channels.

These complaints are often handled separately, creating duplicate work, delays, poor department coordination and a lack of transparency.

Citizens also struggle to know whether their complaints have been acknowledged, assigned or resolved.

## 2. Proposed Solution

CivicLens AI is an AI-assisted civic complaint management platform designed to simplify civic issue reporting and improve public accountability.

The platform analyses citizen-submitted images and descriptions, identifies the type of civic issue, suggests its priority level and recommends the responsible department.

It also supports duplicate complaint identification, unique complaint ID generation and complaint status tracking.

## 3. How CivicLens AI Works

1. **Complaint Submission:** Citizens submit an issue with location, description and an optional image.
2. **AI Analysis:** AI analyses the submitted information to identify the civic issue.
3. **Priority Detection:** The system suggests High, Medium or Low priority.
4. **Department Assignment:** The appropriate civic department is recommended.
5. **Duplicate Detection:** Similar complaints are checked to identify repeated reports.
6. **Complaint Tracking:** A unique complaint ID is generated to track the case.
7. **Admin Dashboard:** Administrators can review complaints and update their status.
8. **Public Transparency:** Citizens can view complaint progress through the public tracker.

## 4. Key Features

- Image-based civic issue reporting.
- AI-powered issue classification.
- Automatic priority recommendation.
- Smart department recommendation.
- Duplicate complaint detection.
- Unique complaint ID generation.
- Complaint status tracking.
- Admin dashboard.
- Public complaint tracking.
- Deadline and overdue monitoring.

## 5. EPOCH ZERO Problem Statement Alignment

| Problem Statement Requirement | CivicLens AI Solution |
|---|---|
| Multiple reporting channels | Captures complaint reporting channel |
| Duplicate complaints | Identifies possible repeated reports |
| One central complaint record | Associates duplicate reports with an existing case |
| Department routing | AI-assisted department recommendation |
| Priority identification | High, Medium and Low priority |
| Complaint tracking | Unique complaint ID and status |
| Public transparency | Public complaint tracker |
| Delayed complaints | Deadline-based overdue indicators |

## 6. Technology Stack

**Frontend**
- HTML
- CSS
- JavaScript

**Backend**
- Python
- Flask

**AI Integration**
- Google Gemini API

**Database**
- SQLite

**Development Tools**
- Visual Studio Code
- Git
- GitHub

## 7. Project Structure

```text
CivicLens-AI/
│
├── app.py
├── database.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── index.html
│   ├── report.html
│   ├── dashboard.html
│   └── ai_result.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── uploads/
│
└── test_gemini.py
```

## 8. Installation and Setup

### Step 1: Clone Repository

```bash
git clone https://github.com/Videesha2007/CivicLens-AI-Cognify.git
```

### Step 2: Open Project

```bash
cd CivicLens-AI-Cognify
```

### Step 3: Create Virtual Environment

```bash
python -m venv venv
```

Activate environment on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Gemini API

Create a `.env` file and add:

```env
GEMINI_API_KEY=your_api_key_here
```

Never upload your API key to GitHub.

### Step 6: Run Application

```bash
python app.py
```

Open the local application in your browser using the URL displayed in the terminal.

## 9. Expected Impact

- Reduces repeated complaint handling.
- Improves civic issue identification.
- Helps recommend the responsible department.
- Supports better complaint prioritisation.
- Improves transparency in complaint tracking.
- Helps citizens monitor civic issue resolution.
- Encourages accountability in urban governance.

## 10. Future Enhancements

- GPS-based location verification.
- Advanced semantic duplicate detection.
- Multi-department complaint coordination.
- Automated SMS and email notifications.
- Secure administrator authentication.
- Real-time municipal department integration.
- Automatic escalation of overdue complaints.

## 11. Limitations

CivicLens AI is a hackathon prototype. AI classifications and duplicate matches require validation. Government department integrations, automated citizen notifications and production-grade administrator authentication are future enhancements unless separately implemented.

## 12. Team Information

**Team Name:** Team Cognify

**Project Name:** CivicLens AI

**Hackathon:** EPOCH ZERO 2026

**Organised by:** MIC Club, Sreenidhi Institute of Science and Technology (SNIST)

---

**CivicLens AI – Making Civic Complaint Management Smarter, Faster and More Transparent.**
