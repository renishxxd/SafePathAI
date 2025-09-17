# SafePath AI - Interactive Road Safety Prototype with Gemini AI

**SafePath AI** is a high-fidelity, interactive prototype for a predictive road safety platform, designed as a winning entry for an ideathon. This project demonstrates a system that uses AI to analyze live traffic data, CCTV feeds, and community reports to identify and alert drivers and city planners to high-risk "black spots" in real-time, preventing accidents before they happen.

This repository contains a single, self-contained `index.html` file that runs the entire simulation in your browser.



---

## The Vision

While major cities have advanced traffic solutions, Tier-2 and Tier-3 cities, like Pallipalayam in India, face unique challenges:
* A high volume of **two-wheeler traffic**.
* Irregular movement of **commercial and agricultural vehicles**.
* Infrastructure that struggles to keep up with rapid growth.

SafePath AI is designed to solve these specific problems by being a hyper-local, data-driven safety net for the community, supercharged with advanced AI capabilities from the Gemini API.

---

## ✨ New: Gemini API Integration

This prototype now simulates three powerful features powered by Large Language Models to showcase the next-generation capabilities of SafePath AI.

1.  **AI Driving Assistant ("Ask AI Why"):** When a driver is alerted to a risk zone, a new "Ask AI Why ✨" button appears. Clicking this simulates a call to the Gemini API, which provides a simple, conversational explanation of the danger and a practical safety tip, acting as a helpful co-pilot.

2.  **AI Incident Analyst (For Planners):** When a "near-miss" is reported, planners can click the "Analyze Incident ✨" button. This simulates a call to the Gemini API with a prompt asking it to act as a traffic safety analyst. It provides a root cause analysis and suggests immediate, low-cost countermeasures.

3.  **AI Solution Generator (For Planners):** Planners can describe a complex problem in plain English (e.g., "Too many two-wheelers skidding on Mill Road"). Clicking "Suggest Solution ✨" simulates a call to the Gemini API, asking it to brainstorm a specific, testable intervention, which is then added to the simulation dropdown.

---

## ✅ Core Features Demonstrated

* **Safe Route Recommendation:** Finds both the "Fastest Route" and the "Safest Route."
* **Risk Scoring System:** Assigns a dynamic "Risk Score" to quantify each route's danger level.
* **Real-Time Alerts:** Displays simulated alerts for upcoming hazards.
* **Dynamic Map Visualization:** The map updates with predicted risk zones (red circles) and color-coded routes.
* **Time-Aware Routing:** Toggle between "Day" and "Night" modes to see how risks and safe routes change.
* **User Reports Integration:** The "Report Near-Miss" button instantly feeds data to the planner's dashboard.
* **Emergency Assistance Button:** A functional SOS button to simulate contacting emergency services.
* **Data-Driven Insights Dashboard:** The "Planner" view includes live statistics and a feed of user reports.
* **Personalization:** Users can set safety preferences (avoid dark areas, highways) which influence the routing algorithm.

---

## How to Use This Advanced Demo

1.  **Open `index.html`** in any modern web browser.
2.  **Choose a Role:** Toggle between the **"Driver"** and **"Planner"** views.

### As a Driver:
3.  **Get AI-Powered Alerts:** Wait a few seconds for the initial "Upcoming Risk Zone!" alert. Click the **"Ask AI Why ✨"** button to get a simple explanation from our simulated Gemini AI.
4.  **Find the Safest Route:** Click **"Get Safe Route"** and see how the green route avoids the red risk zones.
5.  **Report an Incident:** Click **"Report Near-Miss"** to send a report to the planner's dashboard.

### As a Planner:
6.  **Analyze Incidents with AI:** In the "Live Near-Miss Feed," click the **"Analyze Incident ✨"** button on a report. A modal will pop up with a detailed analysis and recommended actions, powered by our simulated Gemini AI.
7.  **Brainstorm Solutions with AI:** In the "Intervention Simulation" section, type a problem into the text box (e.g., "Frequent speeding near the market") and click **"Suggest Solution ✨"**. The Gemini AI will generate a new, practical solution and add it to the dropdown list for you to test.

---

## Proposed Tech Stack (For Real-World Implementation)

* **Frontend:** HTML, Tailwind CSS, JavaScript (as prototyped).
* **AI/ML Backend:** Python, TensorFlow/PyTorch, OpenCV.
* **LLM Integration:** **Google AI Platform with the Gemini API** for generative AI features.
* **Data Processing:** Apache Kafka, PostgreSQL with PostGIS.
* **Mobile App:** React Native or Flutter.
* **Cloud Infrastructure:** Google Cloud Platform (GCP) to leverage seamless integration with the Gemini API.