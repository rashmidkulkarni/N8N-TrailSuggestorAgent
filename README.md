# Trail Suggestion Agent with n8n
This project demonstrates how to build an AI-powered hiking trail recommender using n8n, Google Sheets, Google Calendar, Gmail, and OpenWeatherMap.
The agent suggests the best trail for you to take based on:
Today’s weather conditions
Your calendar availability
A list of local trails stored in Google Sheets
At the end of the workflow, the system sends you a daily email with top trail recommendations.
# 🎥 Demo
See the video demo provided above.
The workflow runs on a schedule (at 5am ), checks your inputs, and delivers a personalized trail suggestion to your inbox.
# ⚙️ Workflow Overview
1. Trigger
Schedule Trigger: Runs the workflow at a fixed time (5 AM daily).
2. AI Agent
The AI Agent acts as the brain of the workflow.
Prompt Role: “Trail Recommendation Assistant”
Task: Suggest trails that fit today’s weather and your free time.
Inputs:
Weather from OpenWeatherMap
Calendar availability from Google Calendar
Trail list from Google Sheets
Constraints:
Avoid long trails if you don’t have enough time.
Avoid open/no-shade trails if it’s hot (>85°F).
Avoid muddy trails in rain.
Prefer shaded trails in heat, open trails in cool weather.
Output: Email-ready text with subject & body.
3. Connected Services
OpenWeatherMap → Fetches live weather (temperature, rain, UV, humidity).
Google Calendar → Reads your free/busy slots.
Google Sheets → Stores the list of trails with details (miles, elevation, est. time, shade level).
Gmail → Sends the final recommendation to your inbox.
4. Output
The final output is a formatted email:
Subject:
Today’s Trail Suggestion
Body:
Hi Rasshmi, you’re free from 3–6 PM.  
The weather is sunny and hot (88°F). I suggest:  

1. Frost Woods Trail (1.2 mi, 30 min, high shade) – short and shaded.  
2. Columbia Trail (4 mi, 1.5 hr, shaded) – longer option, still fits your schedule.  
# Trail Data (Google Sheet)
The agent uses a Google Sheet with the following columns:
Name of Trail	Miles	Elevation Gain (ft)	Est. Time	Shade Level	Notes
Frost Woods	1.2	60	30 min	High	Local shaded loop
Columbia Trail	4.0	120	1 hr 30m	High	Longer shaded rail-trail
…	…	…	…	…	…
# How to Run the Demo
Clone this project or replicate the workflow in your own n8n instance.
Create a Google Sheet with trail details.
Connect APIs:
Google Sheets API
Google Calendar API
Gmail API
OpenWeatherMap API (free key available at openweathermap.org)
Update the Agent Prompt (in the AI Agent node) with your preferences.
Deploy the workflow and set a schedule (daily run).
Check your email for trail suggestions!
🛠️ Tech Stack
n8n: Workflow automation platform
LLM (Cohere-command r): Provides reasoning for recommendations
Google Sheets: Stores trail metadata
Google Calendar: Provides availability windows
OpenWeatherMap: Real-time weather conditions
Gmail: Sends daily trail suggestion email
# 🔮 Future Enhancements
Add real-time trail condition reports (mud, closures, crowds).
Integrate fitness tracking apps (Fitbit, Strava) to suggest trails matching fitness goals.
Multi-user support (family/friends trail planner).
