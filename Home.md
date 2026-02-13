Welcome to the fit_friend wiki!


Do you need a friend who can give you advice on both exercise and delicious things? Your Fit friend is here for you :) 

What equipment do you have and which muscles do you want to work on?
<img width="820" height="500" alt="Screenshot 2026-02-13 at 18 18 01" src="https://github.com/user-attachments/assets/fb3ac722-0757-48d4-8ca1-51dd00a60e04" />

Now you're craving something delicious but healthy at the same time!
<img width="820" height="500" alt="Screenshot 2026-02-13 at 18 16 32" src="https://github.com/user-attachments/assets/73c85dfb-840a-4247-b648-557daaa128b0" />

### 1. System Design: Context Segregation
A common issue in LLM apps is "context pollution"—where the model gets confused between different tasks. 
In Fit Friend, I solved this by building a **State-Router**:
* The UI tracks the `mode` (Recipe vs. Workout).
* The system uses a dictionary object `st.session_state.histories` to store unique message lists.
* When a user switches modes, the UI re-renders only the relevant history, preventing the LLM from suggesting cookies during a squat session.

### 2. LLM Performance
I chose **Llama-3.3-70b-versatile** via Groq for this project because:
1.  **Latency:** It provides the "instant" feel necessary for wellness apps.
2.  **Logic:** The 70B parameter model follows the complex markdown formatting in my system prompts more reliably than smaller 8B models.

### 3. Professional Standards
* **Environment Safety:** Used `python-dotenv` to ensure no API keys are ever exposed in source control.
