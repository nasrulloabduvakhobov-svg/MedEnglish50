# 🧒 Healthy Child

A learning app about assessing children’s physical development in preschool education institutions and drawing up the assessment report (*dalolatnoma*).

## Features

- 🎮 **Quiz**: 10 picture questions with explanations, stars and a final rank
- 📝 **Report**: ready-to-use report text built from height, weight, chest circumference, BMI and physical qualities
- 🌙 Light and dark mode switch automatically
- 📱 Works comfortably on phones

## Run it with GitHub Pages

1. On [github.com](https://github.com), create a new **repository**, for example `healthy-child`. Choose **Public**.
2. Click **Add file → Upload files**, upload `index.html` and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Source** choose `Deploy from a branch`, then **Branch**: `main` and `/ (root)`, and click **Save**.
5. After 1–2 minutes the app is available at:

```
https://YOUR-USERNAME.github.io/healthy-child/
```

> ⚠️ The main file must be named exactly `index.html`.

## Editing the questions

The questions are in `index.html`, inside `const Q=[`. Each question has:

- `e`: picture (emoji)
- `q`: question text
- `o`: answer options (**the first one is always the correct answer**; the app shuffles them)
- `x`: explanation shown after answering

## Technology

Plain HTML, CSS and JavaScript. No libraries or server needed.
