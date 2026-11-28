# Sun Test 

## Project Overview

**Sun Test** is an interactive astronomy simulation that explores the question: *Could an alien astronomer detect Earth by observing the Sun?*

The project demonstrates the transit method of exoplanet detection, in which a planet passing in front of its host star causes a small decrease in the star's observed brightness. By simulating stellar brightness data, planetary transits, and observational noise, Sun Test allows users to experiment with the factors that influence whether a planet can be detected.

Users can design their own planets, generate simulated observations, run a detection algorithm, and explore the science behind exoplanet detection through interactive visualizations.

## Group Members

- Aarav
- Ved
- Chaitanya
- Manish
- Deb

## Features

### Home
- Introduces the transit method and the central question of the project.
- Displays an animated demonstration of a planet passing in front of a star.
- Shows how stellar brightness changes during a transit.
- Provides an overview of the experimental process.

### Planet Designer
- Customize a planet's radius, orbital period, and observation duration.
- Use presets representing planets such as Earth, Venus, Neptune, and Jupiter.
- View a visual preview of the planet and its predicted transit.
- Displays calculated transit characteristics, including transit depth and duration.

### Detection Lab
- Generate simulated stellar brightness data.
- Inject a planetary transit signal into simulated observations.
- Run a detection algorithm to search for periodic transit signals.
- Regenerate noise and change viewing windows.
- View detection results and compare different observation durations.

### Science Explorer
- Explore how the transit method works.
- Interact with transit visualizations.
- Compare the effects of different planet sizes.
- Experiment with transit depth, noise, and the number of transits.
- Explore how sunspots and stellar variability affect observations.

### About & Methodology
- Explains the scientific principles and methodology behind the simulation.
- Describes the model's assumptions and limitations.
- Provides additional context on how the simulation and detection process work.

## How to Run the Project

Sun Test runs locally in a web browser and does not require a complex installation.

1. Download or clone this repository.
2. Locate the main HTML file (`index.html`).
3. Open `index.html` in a web browser such as Google Chrome, Microsoft Edge, or Firefox.
4. Navigate through the website using the navigation menu.

No additional software or server setup is required for the basic version.

## Demo Video

[Watch the Sun Test Demonstration Video][(https://aaravsinghal612-hub.github.io/Solar-Sleuth-v2/)

The demonstration video walks through each page of Sun Test and showcases the project's interactive features.

## Scientific Background

Sun Test is based on the transit method of exoplanet detection. When a planet passes in front of its host star from the observer's perspective, it blocks a small fraction of the star's light. Astronomers can observe this decrease in brightness and use repeating transit patterns to identify potential exoplanets.

However, stellar brightness is not perfectly constant. Noise and stellar variability can make planetary signals difficult to distinguish from other changes in brightness. Sun Test simulates these challenges to demonstrate how planet size, orbital period, observation duration, and noise influence detection.

## Limitations

- The observations are simulated rather than collected from a real telescope.
- The model simplifies stellar variability and transit behavior.
- The detection algorithm is a simplified demonstration of signal detection and is not a professional astronomical analysis pipeline.
- The results illustrate the principles of exoplanet detection rather than reproduce real observational conditions.

## Technologies Used

- HTML
- CSS
- JavaScript

---

Sun Test is an educational project designed to make exoplanet detection more accessible by allowing users to experiment with simulated astronomical observations and explore the science behind discovering planets beyond our Solar System.
