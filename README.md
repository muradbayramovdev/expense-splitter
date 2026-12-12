<h1 align="center">💸 Expense Splitter</h1>
 
<p align="center">
  <b>Split trip expenses among friends with the minimum number of transfers.</b><br>
  Enter who paid what, and see who owes whom.
</p>
 
<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/Hosted_on-GitHub_Pages-222?logo=github&logoColor=white">
</p>
 
<p align="center">
  🔗 <a href="https://muradbayramovdev.github.io/expense-splitter/"><b>Live Demo</b></a>
</p>
 
<p align="center">
  <img src="screenshot.png" alt="Expense Splitter screenshot" width="420">
</p>
 
> [!NOTE]
> **Status:** prototype. The layout is desktop-first and is being improved for mobile screens. The interface is in Azerbaijani.
 
## ✨ Features
 
- 👥 Add participants and the amount each of them spent
- 💱 Choose a currency: AZN (₼), USD ($), EUR (€), TRY (₺)
- 🧮 See the total expense and the fair share per person
- 📊 Personal balances: who is owed money (green) and who owes money (red)
- 🔁 A list of who pays whom, using as few transfers as possible
- ✅ Payment progress indicator
- 📋 Copy the result with one click
 
## 🧠 How It Works
 
1. The app adds up all expenses to get the **total**.
2. The total is divided by the number of participants to get each person's **fair share**.
3. Each person's **balance** is what they spent minus the fair share:
   - a **positive** balance means the person should receive money
   - a **negative** balance means the person should pay
4. The app matches people who owe with people who are owed, so the group settles up with the **minimum number of transfers**.
 
**Example:** 5 friends spent 239.00 ₼ in total, so the share is 47.80 ₼ per person.
 
| Name | Spent | Balance |
|------|------:|--------:|
| Əli | 28.00 | −19.80 |
| Murad | 56.00 | +8.20 |
| Leyla | 48.00 | +0.20 |
| Rəşad | 84.00 | +36.20 |
| Aysel | 23.00 | −24.80 |
 
## 🛠️ Tech Stack
 
- HTML, CSS, and vanilla JavaScript in a single `index.html`
- No dependencies and no build step
- Hosted on GitHub Pages
 
## 🚀 Run Locally
 
No installation is needed. Clone the repository and open `index.html` in your browser:
 
```bash
git clone https://github.com/muradbayramovdev/expense-splitter.git
cd expense-splitter
```
 
## 🗺️ Roadmap
 
- [ ] Responsive mobile layout
- [ ] Additional features (to be defined)
 
## 🤖 Development Approach
 
This project started as a take-home assessment for a job application. It was directed by **Murad Bayramov** (requirements, review, and testing), with the implementation developed using AI-assisted tools.
 
## 📬 Author
 
**Murad Bayramov**: [LinkedIn](https://www.linkedin.com/in/muradbayramov251/) · [GitHub](https://github.com/muradbayramovdev)
 
## 📄 License
 
Copyright © 2026 Murad Bayramov. All rights reserved.
 
---
 
<p align="center">Built with ❤️ by <b>Murad Bayramov</b></p>
 
