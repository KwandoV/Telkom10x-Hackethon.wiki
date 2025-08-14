
# 📚 Hackathon Project Wiki — Yes guys, its chat... sorry ( we shall edit as we see fit mos whatever we keep agreeing on from but not limited to the group)

## 🎯 Mission
To develop solutions that enhance customer experience for digital education platforms — making learning predictable, accessible, and interactive.

---

## 📝 Overview
Our application helps users:
- Estimate how long it will take to complete a course based on daily study time.
- Stay consistent with daily reminders.
- Learn hands-free using Text-to-Speech (TTS) in multiple languages.
- (Premium) Interact with an AI tutor that can answer questions in real-time.

---

## 🛠 Judging Criteria Alignment
### **Innovation & Creativity**
- AI tutor that works in real time during TTS playback.
- Personalized learning with adaptive flow and quizzes.
- Multi-language accessibility.

### **UI/UX Design**
- Clean, minimal design.
- 3-step onboarding process.
- Visual progress tracking with gamification elements.

### **Business Presentation**
- Targets busy professionals, visually impaired learners, and multi-taskers.
- Potential in $400B+ global online education market.
- Revenue via premium subscriptions, course provider partnerships.

### **Technical Implementation**
- Hosted live with React frontend & Flask backend.
- APIs: Google TTS, Speech-to-Text, OpenAI GPT, Twilio SMS.
- Cloud database (Firebase/PostgreSQL).

### **Security**
- User authentication with hashed passwords.
- GDPR/POPIA basics.
- Input validation & minimal personal data storage.

---

## ⚡ Variations

### **Variation 1 — Baseline Version (Safe Build)**
#### Core Features:
1. Course Time Estimation
2. Daily Reminders (push/SMS)
3. Text-to-Speech in multiple languages
4. Multi-language support
5. Progress tracking
6. Optional offline audio

**Pros:** Low technical risk, quick to build.  
**Cons:** Less wow factor.

---

### **Variation 2 — Premium Hackathon Version (Showstopper)**
#### Includes all Baseline features PLUS:

**Innovation Bonus Ideas:**
1. **Hands-Free AI Tutor** — Trigger phrase ("Hey LearnMate") pauses TTS for Q&A.
2. **Interactive Quiz Mode** — AI quizzes after each section.
3. **Personalized Summaries** — Voice or text lesson recaps.
4. **Adaptive Learning Flow** — Detects topics user struggles with.
5. **Gamification** — Badges, streaks, milestones.
6. **Smart Recommendations** — Related course suggestions.

**Pros:** High innovation score, impressive demo potential.  
**Cons:** More complex APIs & integrations.

---

## 💻 Tech Stack
- **Frontend:** React + TailwindCSS
- **Backend:** Flask (Python)
- **Database:** Firebase or PostgreSQL
- **APIs:** Google TTS / AWS Polly, Google Speech-to-Text / OpenAI Whisper, OpenAI GPT-4o-mini, Twilio SMS
- **Hosting:** React → Vercel | Flask → Render/Railway

---

## 🎤 Pitch Hooks
**Variation 2:**  
> "E-learning completion rates are only 20%. We help busy learners stay consistent, hands-free, and supported by an AI tutor that’s there whenever they need it — in their own language."

**Variation 1:**  
> "We make online learning predictable, accessible, and convenient — helping users finish courses without falling off track."

---

## 👥 Team Roles
| Role | Focus | Tech Stack |
|------|-------|------------|
| Frontend Dev 1 | UI/UX, course selection, progress page | React, TailwindCSS |
| Frontend Dev 2 | Onboarding, TTS player, reminders UI | React, Google TTS API |
| Backend Dev 1 | API for courses, time estimation, authentication | Flask, Firebase/PostgreSQL |
| Backend Dev 2 | TTS processing, reminder scheduling, hosting | Flask, Twilio API, Hosting |

---

## 🚀 Next Steps
1. Choose variation based on team comfort & time.
2. Build UI wireframes before coding.
3. Implement MVP features first, polish UI next.
4. Prepare a scripted demo for the hackathon.
