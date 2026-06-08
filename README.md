# 🚀 SkBlog - Personal Tech Blog & Study Notes

Welcome to the repository for **SkBlog**, a personal space and study notes repository where I document my journey learning **Data Structures and Algorithms (DSA)**, preparing for job interviews, and mastering **CS Core Subjects**.

**Live Site:** [blog.psatyakiran.in](https://blog.psatyakiran.in/)

## 🔗 Profiles & Connect
- **Portfolio Website:** [psatyakiran.in](https://psatyakiran.in)
- **LeetCode (New Profile):** [satyakiran299](https://leetcode.com/u/satyakiran299/)
- **GitHub:** [satyakiran29](https://github.com/satyakiran29)
- **Google Play:** [Satyakiran (skdev)](https://play.google.com/store/apps/dev?id=9166037782169864125)
- **Twitter / X:** [@satyakiran029](https://twitter.com/satyakiran029)


---

## 🛠️ Tech Stack & Features

- **Jekyll** — Static site generator.
- **Chirpy Jekyll Theme** — A clean, minimal, and responsive theme.
- **Rouge** — Syntax highlighter for code blocks.
- **Google Analytics & Disqus** — Integrated comments and user tracking.
- **Automated Last-Modified Hook** — Automatically updates the post's modification date using Git history.

---

## 💻 Local Development Setup

Follow these steps to run the blog on your local machine.

### 📋 Prerequisites

Ensure you have the following installed:
- **Ruby** (v3.0 or higher recommended). For Windows, download and install **[RubyInstaller for Windows](https://rubyinstaller.org/)** (choose the version with **Devkit**).
- **Git**

Once Ruby is installed, open a **new terminal** and run the following command to install Bundler:
```powershell
gem install bundler
```

> [!IMPORTANT]
> - If you get a **`'gem' is not recognized`** error, it means Ruby is not installed or not added to your system's PATH. Download and run the **[RubyInstaller for Windows](https://rubyinstaller.org/)**, ensure the checkbox to **"Add Ruby executables to your PATH"** is checked during setup, and restart your terminal.
> - If you get a **`'bundle' is not recognized`** error, run `gem install bundler` first in a new terminal window to install Bundler.


### 🚀 Commands to Run the Local Host

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone https://github.com/satyakiran29/skblog.git
   cd skblog
   ```

2. **Install Ruby dependencies**:
   ```bash
   bundle install
   ```

3. **Start the Jekyll local development server**:
   ```bash
   bundle exec jekyll serve
   ```
   *Alternatively, you can use the shorthand:*
   ```bash
   bundle exec jekyll s
   ```

4. **Access the blog**:
   Once the build succeeds, open your browser and navigate to:
   👉 **[http://localhost:4000](http://localhost:4000)**

---

## ✍️ Writing a New Post

To write a new blog post:

1. Create a new file in the `_posts/` directory with the naming convention `YYYY-MM-DD-title.md` (e.g. `2023-12-12-Aniset.md`).
2. Add the required front-matter to the top of your markdown file:

   ```yaml
   ---
   title: "Your Post Title"
   date: YYYY-MM-DD
   categories: [category1, category2]
   tags: [tag1, tag2]
   image:
     path: /assets/img/your-image.jpg  # Optional preview image
   comments: true
   ---
   ```

3. Start writing your content in Markdown below the front-matter.

---

## 🤝 Credits

- **[Chirpy Jekyll Theme](https://github.com/cotes2020/jekyll-theme-chirpy/)** by [cotes2020](https://github.com/cotes2020).

---

## 📄 License

- The website code and theme are available under the **[MIT License](file:///h:/Github/skblog/LICENSE.MIT)**.
- Post content in `_posts/` and images in `assets/img/` are licensed under the **[CC-BY-SA-4.0 Intl](file:///h:/Github/skblog/LICENSE)**.

