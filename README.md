## Lab: Setting Up a Node.js Project Environment

## Lab Overview

In this lab, you will set up a local Node.js development environment from scratch. They will initialize a Node.js project, install and manage dependencies, and configure basic project tooling commonly used in real-world back-end development.

By the end of this lab, you will have a working Node.js project that can be extended in future labs.

---

## Learning Objectives

By completing this lab, you will be able to:

* Verify Node.js and npm installation
* Initialize a Node.js project using `npm`
* Understand the purpose of `package.json`
* Install and manage project dependencies
* Create a basic project structure
* Run a Node.js application locally

---

## Prerequisites

* Basic command-line usage (cd, mkdir, ls/dir)
* Node.js installed (v18+ recommended)
* npm installed (comes with Node.js)
* Code editor (VS Code recommended)

---

## Lab Setup

### Tools Required

* Node.js
* npm
* Terminal / Command Prompt
* VS Code (or equivalent editor)

---

## Part 1: Verify Node.js Environment

### Step 1: Check Node.js Installation

In your terminal, run:

```bash
node -v
```

You should see a version number (e.g., `v18.19.0`).

### Step 2: Check npm Installation

```bash
npm -v
```

You should also see a version number.

✅ **Checkpoint:** Both commands return valid version numbers.

---

## Part 2: Initialize a Node.js Project

### Step 3: Create a Project Folder

```bash
mkdir node-lab-setup
cd node-lab-setup
```

### Step 4: Initialize the Project

Run:

```bash
npm init -y
```

This creates a `package.json` file with default values.

### Step 5: Explore `package.json`

Open `package.json` in your editor and identify:

* `name`
* `version`
* `main`
* `scripts`
* `dependencies`

💡 **Instructor Note:**
Explain that `package.json` is the heart of a Node.js project—it tracks metadata, dependencies, and scripts.

---

## Part 3: Create a Basic Application Entry Point

### Step 6: Create `index.js`

```bash
touch index.js
```

(Windows: `type nul > index.js`)

### Step 7: Add Starter Code

In `index.js`:

```js
console.log("Node.js project is set up and running!");
```

### Step 8: Run the Application

```bash
node index.js
```

✅ **Expected Output:**

```
Node.js project is set up and running!
```

---

## Part 4: Install and Use Dependencies

### Step 9: Install a Dependency (Express)

```bash
npm install express
```

Observe:

* `node_modules/` folder created
* `package-lock.json` file created
* `dependencies` updated in `package.json`

### Step 10: Update `index.js` to Use Express

```js
const express = require("express");

const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.send("Hello from your Node.js server!");
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### Step 11: Run the Server

```bash
node index.js
```

Visit in browser:

```
http://localhost:3000
```

✅ **Checkpoint:** You see “Hello from your Node.js server!”

---

## Part 5: Add a Development Script

### Step 12: Update npm Scripts

In `package.json`, modify the `scripts` section:

```json
"scripts": {
  "start": "node index.js"
}
```

### Step 13: Run Using npm

```bash
npm start
```

💡 **Instructor Note:**
Explain how scripts standardize commands across teams.

---

## Lab Wrap-Up

### Key Takeaways

* Node.js projects are initialized using `npm init`
* `package.json` manages dependencies and scripts
* Dependencies are installed locally per project
* Node applications can be run directly or via npm scripts

---

## Stretch (Optional, if time allows)

* Install `nodemon` as a dev dependency
* Add a `.gitignore` file for `node_modules`
* Change the server port using an environment variable

---

## Deliverables

Students should submit:

* Project folder with:

  * `package.json`
  * `package-lock.json`
  * `index.js`
* Screenshot or terminal output showing the server running
