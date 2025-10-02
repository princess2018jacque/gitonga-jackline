# USIU First-Year Companion (v1)

## Project Summary
This is a lightweight static microsite built for USIU’s Student Affairs office.  
It helps first-year students during Orientation Week by providing:
- A personalized greeting using their name.
- A simple campus cost & snack budget estimator.
- A theme toggle (day/night mode).  

Built with **HTML5, CSS, and vanilla JavaScript only**. Runs inside a Docker container for portability.

---

## Run Locally (No Docker)
1. Open the file `public/index.html` in your browser.  
2. On load, it will prompt for your name and display your greeting.  
3. Click **Run Estimator** to calculate weekly costs.  
4. Use **Toggle Theme** to switch background colors.

---

## Run with Docker
1. Build the Docker image:
   ```bash
   docker build -t usiu-first-year:v1 .
