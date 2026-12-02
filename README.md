<div align="center">

# 🥗 GreenBite

### Nourish Your Body. Energize Your Life.

A responsive wellness and nutrition website that brings healthy recipes, nutrition estimates, workout ideas, and mindfulness tools together in one place.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![JSON](https://img.shields.io/badge/JSON-data-292929?style=for-the-badge&logo=json&logoColor=white)

[Explore the repository](https://github.com/Saajith2004/Website-Development-Assignment)

</div>

---

## 🌿 About GreenBite

GreenBite is a front-end web development project designed to make everyday wellness information and simple self-care tools easy to explore.

The website brings together recipe discovery, a calorie and macronutrient calculator, a workout generator, and mindfulness activities. It is built with HTML, CSS, and vanilla JavaScript, with JSON files used to organise recipe and workout information.

> **Project note:** GreenBite is currently a front-end demonstration. It does not use a backend, user accounts, or a remote database.

## ✨ Features

| Section | What it does |
|---|---|
| 🏠 **Home** | Introduces GreenBite with wellness content, daily health tips, and animated display statistics. |
| 🥗 **Healthy Recipes** | Loads recipe data from JSON and lets visitors search, filter by category, and view recipe details, ingredients, steps, and nutrition information. |
| 📊 **Nutrition Calculator** | Estimates Basal Metabolic Rate (BMR), Total Daily Energy Expenditure (TDEE), and a suggested macronutrient breakdown from the values entered by the visitor. |
| 💪 **Workout Generator** | Suggests exercises based on selected body part and available equipment, using locally stored workout data. |
| 🧘 **Mindfulness** | Includes a guided breathing animation, a meditation timer with presets, ambient sound controls, and local session tracking. |
| 📩 **Contact & Feedback** | Demonstrates form validation, an FAQ section, and browser-side storage for feedback and newsletter entries. |

## 🧰 Built With

| Technology | How it is used |
|---|---|
| **HTML5** | Page structure and semantic content |
| **CSS3** | Layout, styling, responsive behaviour, and animations |
| **JavaScript (Vanilla)** | Interactions, calculations, filtering, timers, and browser storage |
| **JSON** | Structured recipe and workout data |
| **Local Storage** | Stores selected demo data in the visitor's browser |
| **Google Fonts** | Poppins and Open Sans typography |

## 📁 Project Structure

```text
Website-Development-Assignment/
├── index.html
├── recipes.html
├── calculator.html
├── workout.html
├── mindfulness.html
├── contact.html
├── manifest.json
├── css/
│   ├── style.css
│   ├── home.css
│   ├── recipes.css
│   ├── calculator.css
│   ├── workout.css
│   ├── mindfulness.css
│   └── contact.css
├── js/
│   ├── script.js
│   ├── home.js
│   ├── recipes.js
│   ├── calculator.js
│   ├── workout.js
│   ├── mindfulness.js
│   └── contact.js
├── data/
│   ├── recipes.json
│   └── workouts.json
├── images/
└── sounds/
```

## 🚀 Run Locally

### Requirements

- A modern web browser
- Visual Studio Code or another code editor
- A local development server (recommended for loading JSON files)

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/Saajith2004/Website-Development-Assignment.git
   ```

2. Open the project folder:

   ```bash
   cd Website-Development-Assignment
   ```

3. Open the folder in Visual Studio Code.

4. Start the project using the **Live Server** extension, then open the local address shown by the extension in your browser.

You can also use another local static web server. Running through a local server is recommended instead of opening the HTML files directly, because the application fetches JSON data.

## 🖼️ Screenshots

Screenshots of the actual application should be added here so visitors can quickly understand the project.

Suggested screenshots:

- Home page
- Recipe search and recipe details
- Nutrition calculator results
- Workout generator result
- Mindfulness and meditation tools
- Contact and FAQ section

After adding screenshots to a folder such as `docs/screenshots/`, embed them in this section. For example:

```md
![GreenBite home page](docs/screenshots/home.png)
```

## 🔒 Data & Privacy

- Recipe and workout information is loaded from project JSON files.
- Feedback, newsletter entries, and mindfulness session counts use browser `localStorage`.
- The current project does not send these entries to a server.
- Clearing browser site data may remove information stored by the demo.
- The nutrition calculator provides estimates for demonstration and general informational purposes; it is not medical advice.

## ⚠️ Current Limitations

- There is no backend API or remote database.
- There is no user authentication or cloud-based personal profile.
- Feedback and newsletter entries are not delivered to an administrator.
- Data stored in Local Storage is limited to the browser and device being used.
- A public live demo link can be added here after the site is deployed.

## 🔮 Possible Future Improvements

- Deploy the website and add a live demo link.
- Add a backend and database for user accounts and saved data.
- Connect the contact form to a secure submission service.
- Improve accessibility, keyboard navigation, and form feedback.
- Add more recipes, workout options, and filtering features.
- Add automated tests and improve cross-browser testing.

## 👨‍💻 Developer

**Mohamed Saajith**  
BSc (Hons) Cybersecurity Student

- GitHub: [@Saajith2004](https://github.com/Saajith2004)
- Project repository: [Website-Development-Assignment](https://github.com/Saajith2004/Website-Development-Assignment)

---

<div align="center">

**🥗 Eat Healthy. Stay Active. Live Better.**

Made with ❤️ by Mohamed Saajith

</div>
