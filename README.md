# RHU Careers — Management of Job & Internship Offers

A smart, secure, and centralized platform that connects **students, alumni, professionals, and admins** at RHU to streamline **job/internship discovery, applications, events, mentoring, and real-time communication** — with **AI-assisted guidance, CV analysis, and job matching**.

## ✨ Core Value
- One place for **discovering opportunities**, **networking with professionals**, and **tracking applications**.
- Built with modern, scalable technologies and **robust privacy/security** practices.

## 👥 User Roles & Capabilities

### Students & Alumni
- Create/update profiles, upload CV/portfolio
- **Smart job search** with filters (type, major) and **application tracking**
- **Career suggestions** based on entered skills (ML)
- **Mentorship** (book meetings with mentors), **events** (register, reminders, feedback)
- **Real-time messaging** with professionals
- **Job alerts** and notifications 

### Professionals (Employers/Departments)
- Post and manage jobs; review candidates; update application status
- View student/alumni profiles & CVs; **AI-powered CV analysis/summarization**
- Host events/workshops; see basic engagement insights
- Real-time messaging with candidates

### Administrators
- Approve/reject job postings; manage accounts & permissions
- Platform activity overview and basic analytics
- **Job evaluation** support tool (e.g., salary/major/requirements checks) 

## 🤖 Intelligence Features
- **Career Suggestion (Supervised ML):** Logistic Regression on skills → recommended careers  
- **Job Matching (Content-Based):** TF-IDF + cosine similarity over titles/descriptions/requirements  
- **AI Chatbot:** 24/7 assistant for navigation, job search, and profile help  
- **CV Analyzer:** automatic extraction & summary for quicker screening 


## 🏗️ Architecture & Tech Stack
- **Frontend:** HTML, CSS (Bootstrap), JavaScript  
- **Backend:** **Laravel (PHP)** + **MySQL**  
- **ML Services:** **Python** (scikit-learn) exposed via **Flask** APIs  
- **Security & Privacy:** role-based access, protected data flows, and compliance focus

## 🗃️ Data Model (high level)
Entities include **Users, Professionals, Admin, Job_Posting, Job_Applications, Events, Event_Seats, Experience, Feedback, Meetings, Skills, Chats**, plus junction tables (e.g., Job_Skills). Relationships support the full recruiting and mentoring lifecycle. 

## 🧪 Usability Snapshot
A survey of RHU participants reported strong results for **ease of navigation, visual appeal, chatbot helpfulness, and overall satisfaction**, with high willingness to recommend the platform to peers. 

## 📩 Source Code

This repository hosts the project summary and public assets.  
If you’d like access to the **full source code**, please email **raneem.alzarif4@gmail.com** with your name and purpose (e.g., academic review, hiring).

