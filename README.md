# 🏡 Real Estate AI Voice Agent

An automated, low-latency AI voice assistant built for real estate agencies to instantly call, qualify, and book leads. 

## 🚀 Overview
"Speed to Lead" is everything in real estate. This AI agent acts as a 24/7 front-line employee that calls leads within 5 seconds of form submission. It doesn't just read a script; it actively listens, gracefully handles interruptions, and dynamically qualifies prospects before booking them directly into a CRM calendar. 

<video src="./demo.mp4" controls="controls" width="100%">
</video>

## ✨ Key Features
* **Ultra-Fast Response:** Initiates calls within 5 seconds to maximize lead conversion.
* **Human-Like Latency:** Actively listens and responds with natural conversational timing.
* **Interruption Handling:** Instantly stops talking when the prospect interjects.
* **Intelligent Qualification:** Gathers and verifies data on Budget, Location, and Timeline.
* **Direct Booking:** Integrates with CRM calendars to automatically schedule appointments.

## 🛠️ Tech Stack
* **[Voiceflow](https://www.voiceflow.com/):** Conversational logic, dialogue management, and state tracking.
* **[Vapi.ai](https://vapi.ai/):** Voice synthesis, transcription, and telephony pipeline.
* **[Make](https://www.make.com/):** Webhook routing and automation execution.
* **GoHighLevel:** CRM data management and calendar booking.

## ⚙️ How it Works
1. A lead fills out a form in GoHighLevel.
2. A webhook triggers Make.com, pushing the lead's data to Vapi.ai.
3. Vapi initiates the phone call utilizing the Voiceflow conversational logic.
4. If qualified, a webhook sends the booking data back to GoHighLevel to secure the appointment.

---
**Created by [Abir Adnan](https://www.linkedin.com/in/abir-adnan-97bba8214)**
