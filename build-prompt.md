# MechSim AI — Main Build Prompt

Build a working web application called MechSim AI, designed to help first-year engineering students learn kinematics and dynamics.

The application should look like a modern engineering study platform, with a dark theme, blue and purple accents, clean navigation, and a simple interface.

## Main Features

### 1. Three Study Activities

Create three activities students can select:

- Homework Help
- Practice Questions
- Learn a Concept

Use Gemini to power the tutoring conversations.

### 2. Homework Help

Students can type or paste homework problems. Gemini should guide them through the solution step by step, asking one question at a time instead of immediately revealing the answer.

Students should be able to request hints, skip explanations, and ask for complete solutions when needed.

### 3. Practice Questions

Allow students to generate practice questions based on their selected topic or uploaded study material.

Include easy, medium, and difficult settings.

Ask one question at a time, check answers, explain mistakes, and track progress within the session.

### 4. Learn a Concept

Allow students to select a kinematics or dynamics topic and receive simple explanations, examples, and optional practice questions.

### 5. Upload Study Material

Create an upload area supporting lecture PDFs, notes, and homework documents.

The application should extract usable content and provide it to Gemini as study context.

Use uploaded materials as the primary source. Do not invent material if a file cannot be read.

### 6. Interactive Physics Simulations

Create a working inclined-plane simulation as the first supported simulation.

When a student works on a relevant problem, display a "Show Simulation" button beside the question.

Clicking it should open an interactive simulation panel beside the conversation, without replacing the question.

The inclined-plane simulation must include:

- A block on a sloped surface
- Adjustable mass, incline angle, and kinetic friction
- Force arrows showing gravity, normal force, and friction
- Correct acceleration calculations
- A "Play it out" button that animates the block
- Play, pause, and reset controls
- Real-time updates when variables change

Use actual physics calculations and a working animation, not a static illustration.

The simulation must handle sign conventions and opposing friction correctly. Do not assume a block will slide down from rest when friction prevents motion.

Support one-dimensional constant-acceleration motion as a second simulation if practical.

Only show simulation buttons for simulations that are actually implemented.

### 7. Gemini Tutoring Behaviour

Implement the conversational tutoring instructions from my finalized Development Cycle 4 system prompt, which I will provide separately.

Keep answers short and conversational, ask one main question at a time, and correct mistakes one step at a time.

Respect what activity the student requests. Do not automatically start a quiz when the student asks for a simulation.

### 8. Application Requirements

Use a responsive layout suitable for desktop and mobile.

Show the tutoring conversation and simulation side by side on desktop.

Preserve conversation history within the current session.

Include loading indicators and helpful error messages.

Keep Gemini API credentials secure using the environment's supported integration. Never hardcode secrets into frontend code.

Ensure the main features actually work rather than displaying nonfunctional placeholder buttons.

Build the initial working application so I can test the features and request further improvements.
