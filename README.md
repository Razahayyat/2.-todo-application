# My Daily Tasks

A static, responsive task dashboard created by **Raza Hayyat** for the DigiSkills 3.0 Full Stack Development with MERN assignment.

## Project structure

```text
todo-application/
├── index.html
├── css/
│   └── style.css
└── README.md
```

## Run the website

Open `index.html` in a web browser, or open the project folder in Visual Studio Code and use **Open with Live Server** if that extension is installed. No server, package installation, or internet connection is required.

The page is intentionally static: controls are visual examples and do not save, edit, filter, or delete tasks.

## Capture assignment screenshots

1. Open `index.html` in a browser and maximize the window for the desktop view.
2. Capture the page with **Windows + Shift + S**. Save the image as `todo-desktop.png`.
3. For a mobile view, press **F12** to open browser developer tools, enable the device toolbar (or press **Ctrl + Shift + M**), and select a phone-sized viewport.
4. Capture the mobile layout with **Windows + Shift + S** and save it as `todo-mobile.png`.
5. Insert both images into the DigiSkills MS Word assignment, add captions such as “Desktop Dashboard” and “Mobile Dashboard,” and save the document.

## Git commits

The assignment can be recorded as three separate commits:

```bash
git add index.html README.md
git commit -m "Add HTML structure"
git add css/style.css
git commit -m "Add CSS styling"
git add css/style.css
git commit -m "Make application responsive"
```

The last two commits assume the stylesheet is first added with its desktop/tablet base styles, then updated with the responsive rules.

## Publish on GitHub

Create an empty repository named `todo-application` on GitHub. Then, from this project folder, connect it and push only when ready:

```bash
git remote add origin https://github.com/YOUR-USERNAME/todo-application.git
git branch -M main
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. These commands are instructions only; nothing is pushed by this project.
