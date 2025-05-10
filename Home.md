<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📝 Meal Decision App Wiki</h1>
<p>Welcome to the <strong>Meal Decision App Wiki</strong>! This guide provides detailed documentation to help you understand, use, and contribute to the Meal Decision App project.</p>
<hr>
<h2>📖 Table of Contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#introduction">Introduction</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#getting-started">Getting Started</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#feature-overview">Feature Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#technologies">Technologies</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#data-structure">Data Structure</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#faq">FAQ</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#contributing">Contributing</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#roadmap">Roadmap</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#license">License</a></p>
</li>
</ol>
<hr>
<h2>🔍 Introduction</h2>
<p>The <strong>Meal Decision App</strong> is a browser-based tool designed to help users quickly decide what to eat based on meal type and diet. With a customizable food database and a fun "Spin the Wheel" feature, users can personalize their experience and make meal choices exciting.</p>
<hr>
<h2>🚀 Getting Started</h2>
<ul>
<li>
<p><strong>Clone the repository:</strong></p>
<pre><code class="language-bash">git clone https://github.com/your-username/meal-decision-app.git
</code></pre>
</li>
<li>
<p><strong>Navigate to the directory:</strong></p>
<pre><code class="language-bash">cd meal-decision-app
</code></pre>
</li>
<li>
<p><strong>Launch the app:</strong><br>
Open <code inline="">index.html</code> in your web browser.</p>
</li>
</ul>
<hr>
<h2>🛠️ Feature Overview</h2>

Feature | Description
-- | --
Add Food Items | Add meals with labels for meal type (breakfast, lunch, dinner) and diet (veg, non-veg).
View Food Items | Filter and view added food items based on meal time and dietary preference.
Spin the Wheel | Randomly selects a meal with a spinner animation.
Error Handling | Displays modal errors if less than 10 items are present for the selected criteria.
Data Persistence | Saves food items to local storage so data is retained between browser sessions.
Responsive Design | Mobile-friendly layout using TailwindCSS.


<hr>
<h2>🖥️ Technologies</h2>
<ul>
<li>
<p><strong>HTML5</strong></p>
</li>
<li>
<p><strong>CSS3 (TailwindCSS)</strong></p>
</li>
<li>
<p><strong>JavaScript (Vanilla)</strong></p>
</li>
<li>
<p><strong>Local Storage API</strong></p>
</li>
</ul>
<hr>
<h2>🗄️ Data Structure</h2>
<p>The app saves food items in local storage in this format:</p>
<pre><code class="language-js">{
  veg: {
    breakfast: ['Item1', 'Item2'],
    lunch: ['Item3'],
    dinner: []
  },
  'non-veg': {
    breakfast: [],
    lunch: ['Item4'],
    dinner: ['Item5']
  }
}
</code></pre>
<hr>
<h2>❓ FAQ</h2>
<p><strong>Q: Why do I need 10 items to spin the wheel?</strong><br>
A: To ensure fair randomization and avoid repetition, the app enforces a minimum of 10 items.</p>
<p><strong>Q: Does my data get deleted when I close the browser?</strong><br>
A: No, data is stored using local storage and stays until you manually clear it or reset the browser storage.</p>
<p><strong>Q: Can I export my food list?</strong><br>
A: Not yet. This is a planned feature for future updates.</p>
<hr>
<h2>🤝 Contributing</h2>
<p>We welcome contributions! Please:</p>
<ol>
<li>
<p>Fork the repository.</p>
</li>
<li>
<p>Create your feature branch (<code inline="">git checkout -b feature/AmazingFeature</code>).</p>
</li>
<li>
<p>Commit your changes (<code inline="">git commit -m 'Add some AmazingFeature'</code>).</p>
</li>
<li>
<p>Push to the branch (<code inline="">git push origin feature/AmazingFeature</code>).</p>
</li>
<li>
<p>Open a Pull Request.</p>
</li>
</ol>
<hr>
<h2>🛣️ Roadmap</h2>
<ul>
<li>
<p>🔜 Export/Import food list.</p>
</li>
<li>
<p>🔜 User accounts and cloud sync.</p>
</li>
<li>
<p>🔜 Meal ratings and favorites.</p>
</li>
<li>
<p>🔜 Dark mode toggle.</p>
</li>
</ul>
<hr>
<h2>📄 License</h2>
<p>Distributed under the MIT License. See <a href="https://chatgpt.com/LICENSE">LICENSE</a> for more information.</p>
<hr>
<blockquote>
<p><em>For further questions or feedback, please open an issue on GitHub or contact us via the repository page.</em></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 📝 Meal Decision App Wiki

Welcome to the **Meal Decision App Wiki**! This guide provides detailed documentation to help you understand, use, and contribute to the Meal Decision App project.

---

## 📖 Table of Contents

1. [[Introduction](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#introduction)](#introduction)
2. [[Getting Started](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#getting-started)](#getting-started)
3. [[Feature Overview](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#feature-overview)](#feature-overview)
4. [[Technologies](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#technologies)](#technologies)
5. [[Data Structure](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#data-structure)](#data-structure)
6. [[FAQ](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#faq)](#faq)
7. [[Contributing](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#contributing)](#contributing)
8. [[Roadmap](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#roadmap)](#roadmap)
9. [[License](https://chatgpt.com/c/681f5b4e-4b58-800d-94d4-e40e366b4b29#license)](#license)

---

## 🔍 Introduction

The **Meal Decision App** is a browser-based tool designed to help users quickly decide what to eat based on meal type and diet. With a customizable food database and a fun "Spin the Wheel" feature, users can personalize their experience and make meal choices exciting.

---

## 🚀 Getting Started

* **Clone the repository:**

  ```bash
  git clone https://github.com/your-username/meal-decision-app.git
  ```
* **Navigate to the directory:**

  ```bash
  cd meal-decision-app
  ```
* **Launch the app:**
  Open `index.html` in your web browser.

---

## 🛠️ Feature Overview

| Feature           | Description                                                                             |
| ----------------- | --------------------------------------------------------------------------------------- |
| Add Food Items    | Add meals with labels for meal type (breakfast, lunch, dinner) and diet (veg, non-veg). |
| View Food Items   | Filter and view added food items based on meal time and dietary preference.             |
| Spin the Wheel    | Randomly selects a meal with a spinner animation.                                       |
| Error Handling    | Displays modal errors if less than 10 items are present for the selected criteria.      |
| Data Persistence  | Saves food items to local storage so data is retained between browser sessions.         |
| Responsive Design | Mobile-friendly layout using TailwindCSS.                                               |

---

## 🖥️ Technologies

* **HTML5**
* **CSS3 (TailwindCSS)**
* **JavaScript (Vanilla)**
* **Local Storage API**

---

## 🗄️ Data Structure

The app saves food items in local storage in this format:

```js
{
  veg: {
    breakfast: ['Item1', 'Item2'],
    lunch: ['Item3'],
    dinner: []
  },
  'non-veg': {
    breakfast: [],
    lunch: ['Item4'],
    dinner: ['Item5']
  }
}
```

---

## ❓ FAQ

**Q: Why do I need 10 items to spin the wheel?**
A: To ensure fair randomization and avoid repetition, the app enforces a minimum of 10 items.

**Q: Does my data get deleted when I close the browser?**
A: No, data is stored using local storage and stays until you manually clear it or reset the browser storage.

**Q: Can I export my food list?**
A: Not yet. This is a planned feature for future updates.

---

## 🤝 Contributing

We welcome contributions! Please:

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 🛣️ Roadmap

* 🔜 Export/Import food list.
* 🔜 User accounts and cloud sync.
* 🔜 Meal ratings and favorites.
* 🔜 Dark mode toggle.

---

## 📄 License

Distributed under the MIT License. See [[LICENSE](https://chatgpt.com/LICENSE)](../LICENSE) for more information.

---

> *For further questions or feedback, please open an issue on GitHub or contact us via the repository page.*