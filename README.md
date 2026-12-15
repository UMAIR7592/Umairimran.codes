# 💼 Muhammad Umair | AI Engineer Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Yes-06b6d4)

A modern, responsive personal portfolio website for **Muhammad Umair**, a BS Artificial Intelligence student at the University of Engineering and Technology (UET), Lahore.

The site presents my introduction, academic journey, skills, projects and contact details in a clean dark theme with glassmorphism cards. It is built with plain **HTML, CSS and JavaScript** in a single file, with no frameworks or build step.

🔗 **Live website:** `https://umairimrancodes.vercel.app/`  *(replace with your link)*

---

## ✨ Features

- **Hero section** with animated heading, typewriter text and call-to-action buttons
- **About section** with a full photo background and clear text on top
- **Academic Odyssey** timeline showing my education path, from Matriculation to UET
- **Skills section** organised into Programming, Machine Learning, Data & Libraries, Engineering and Tools
- **Projects section** with cards that link to each GitHub repository
- **Contact section** with social links and a working contact form
- **Resume download** buttons
- Smooth scrolling, active-section highlight in the navigation bar, and a full-screen mobile menu
- Different background styling for every section (light beams, circuit lines, aurora glow, grain texture)
- Fully **responsive**: desktop, tablet and mobile
- **Accessible**: keyboard-friendly controls, visible focus outlines and support for reduced motion

---

## 🛠️ Tech Stack

| Technology | Use |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling, gradients, glass effects, responsive layout |
| JavaScript (vanilla) | Navigation, scroll effects, typewriter, contact form |
| [Font Awesome](https://fontawesome.com) | Icons |
| [Google Fonts](https://fonts.google.com) | Sora and Inter fonts |
| [FormSubmit](https://formsubmit.co) | Sends contact form messages to my email |

---

## 🗂️ Project Structure

```
.
├── index.html                  # the complete website (HTML, CSS, JS, and the About photo)
├── Muhammad_Umair_Resume.pdf   # resume file used by the "View Resume" button
├── Muhammad_Umair__Resume.pdf  # resume file used by the "Download Resume" button (hero)
└── README.md
```

> **Note:** the two resume buttons point to two slightly different file names (one underscore and two underscores). Make sure both files exist, or change the links in `index.html` so they use the same file name.

---

## 🚀 Run It Locally

No installation is needed.

1. Download or clone the repository:
   ```bash
   git clone https://github.com/UMAIR7592/<your-repository-name>.git
   cd <your-repository-name>
   ```
2. Open `index.html` in your browser.

For the best test (especially the contact form), run a small local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

---

## 🌐 Deploy on GitHub Pages

1. Push the files to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute, your site will be live at `https://UMAIR7592.github.io/<your-repository-name>/`.

---

## 📬 Contact Form Setup

The contact form uses [FormSubmit](https://formsubmit.co):

- The first time someone submits the form, FormSubmit sends an **activation email** to the address in the form. Click the activation link in that email once. Messages are rejected until you do.
- The form may not work when the page is opened as a local file (`file://`). Test it on your hosted site or through a local server.

---

## ✏️ How to Customize

- **Text and projects:** edit the HTML inside `index.html`. Each section has a comment such as `<!-- Projects Section -->`.
- **Add a project:** copy one `project-card` block in the Projects section and change the title, description, tags and GitHub link.
- **Colors:** change the values in the `:root { ... }` block at the top of the CSS.
- **Contact email:** change the email address in the contact links and in the form `action` URL.

---

## 📁 Featured Projects

| Project | Tech |
|---|---|
| [House Price Prediction System](https://github.com/UMAIR7592/House_Price_prediction) | Python, scikit-learn, Pandas |
| [Parameterized ALU Design](https://github.com/UMAIR7592/Parameterized_ARITHMETIC_LOGIC_UNIT) | Verilog HDL, Vivado, QuestaSim, FPGA |
| [AI-Inspired Scientific Calculator](https://github.com/UMAIR7592/AI--SIENTIFIC--CALUCLATOR) | C++, Parsing, Algorithms |
| [Vehicle Rental System](https://github.com/UMAIR7592/Vehichle-Rental-System) | C++, OOP |
| [Three-Player Tic-Tac-Toe](https://github.com/UMAIR7592/Tic-Tac-Toe-Game-3-players) | C++, Arrays, Game Logic |

---

## 👤 Author

**Muhammad Umair**
BS Artificial Intelligence, University of Engineering and Technology (UET), Lahore

- GitHub: [UMAIR7592](https://github.com/UMAIR7592)
- LinkedIn: [umair-me](https://www.linkedin.com/in/umair-me)
- Email: 2025sai090@student.uet.edu.pk

---

⭐ If you like this portfolio, feel free to star the repository.
