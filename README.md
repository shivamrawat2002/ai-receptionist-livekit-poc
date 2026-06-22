# AI Receptionist Voice Agent using LiveKit

An AI-powered receptionist voice agent built using LiveKit Agents that handles customer interactions, appointment inquiries, message capture, and front-desk assistance through natural voice conversations.

---

## Project Overview

Many clinics and service-based businesses receive a large number of calls related to appointments, customer inquiries, and support requests. Managing these interactions manually increases operational costs and can lead to missed calls, longer wait times, and inconsistent customer experiences.

This project demonstrates an AI Receptionist Voice Agent capable of engaging with callers in real-time, understanding their intent, answering common questions, collecting caller information, and guiding users through appointment-related workflows.

---

## Features

- Real-Time Voice Conversations
- AI-Powered Receptionist
- Appointment Inquiry Handling
- Caller Information Collection
- FAQ Support
- Voice and Text Interaction
- Natural Language Understanding
- Human-Like Responses
- 24/7 Availability
- Customizable Receptionist Prompt

---

## Solution Architecture

```text
Caller
   ↓
LiveKit Voice Stream
   ↓
Speech-to-Text (STT)
   ↓
AI Receptionist Agent (LLM)
   ↓
Business Logic & Intent Handling
   ↓
Text-to-Speech (TTS)
   ↓
Caller Response
```

---

## Tech Stack

### Conversational AI
- LiveKit Agents
- Large Language Model (LLM)

### Speech Processing
- Speech-to-Text (STT)
- Text-to-Speech (TTS)

### Backend
- Python
- LiveKit Agent Framework

### Communication
- Real-Time Audio Streaming
- Web-Based Voice Interface

### Development Tools
- GitHub
- Visual Studio Code

---

## Use Cases

- Clinics and Hospitals
- Dental Practices
- Diagnostic Centers
- Wellness Centers
- Customer Support Desks
- Appointment-Based Businesses
- Service Organizations

---

## How It Works

1. User starts a voice conversation.
2. LiveKit streams audio in real time.
3. Speech-to-Text converts speech into text.
4. The AI agent analyzes the user's intent.
5. Business rules guide the conversation flow.
6. Text-to-Speech generates a natural voice response.
7. The response is streamed back to the user.

---

## Example Conversation

### Appointment Inquiry

**User:** Hello, I would like to book an appointment.

**Agent:** Certainly. May I have your name please?

**User:** Rahul Sharma.

**Agent:** Thank you Rahul. Could you briefly tell me the reason for your visit?

### General Inquiry

**User:** What services do you provide?

**Agent:** I can assist with general inquiries and appointment-related requests. For detailed service information, a representative can provide additional guidance.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/shivamrawat2002/ai-receptionist-livekit-poc.git

cd ai-receptionist-livekit-poc
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / Mac**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
LIVEKIT_URL=your_livekit_url
LIVEKIT_API_KEY=your_api_key
LIVEKIT_API_SECRET=your_api_secret

OPENAI_API_KEY=your_openai_key
```

### Run the Agent

```bash
python agent.py
```

---

## Project Deliverables

- AI Receptionist Voice Agent
- Real-Time Voice Communication System
- Appointment Inquiry Workflow
- Caller Information Collection Workflow
- FAQ Handling System
- Documentation and Architecture Design
- GitHub Repository
- Project Demonstration Video

---

## Business Impact

### Operational Efficiency

Handles customer inquiries automatically and reduces receptionist workload.

### 24/7 Availability

Provides assistance even outside normal business hours.

### Cost Reduction

Reduces operational costs associated with manual call handling.

### Improved Customer Experience

Provides instant responses and reduces caller wait times.

### Scalability

Can support increasing call volumes without additional staffing.

---

## Future Enhancements

- Calendar Integration
- Automated Appointment Scheduling
- CRM Integration
- Multi-Language Support
- Call Analytics Dashboard
- Patient Record Lookup
- SMS Notifications
- Email Notifications

---

## Demo Video

https://drive.google.com/file/d/1DS3ee3-as7yIVen9RbFi9IBhnwU3Fnhn/view?usp=sharing

---

## GitHub Repository

https://github.com/shivamrawat2002/ai-receptionist-livekit-poc

---

## Author

**Shivam Rawat**

AI Receptionist Voice Agent using LiveKit - Proof of Concept (POC)