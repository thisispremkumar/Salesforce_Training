# Day 4 - Placement Management System UI (Lightning Web Components)

## Overview
Today marked the transition from backend development to building the user interface layer for the **Placement Management System**. Using **Lightning Web Components (LWC)**, I created a responsive, interactive home page dashboard for students and placement officers without relying on Apex or database queries.

---

## 📖 Key Takeaways & Concepts

### 1. What is Lightning Web Components (LWC)?
Lightning Web Components is Salesforce's modern UI framework built directly on modern **Web Standards** (HTML5, modern JavaScript, CSS). It allows developers to build fast, lightweight, lightweight, and reusable custom components that run natively in web browsers.

### 2. Why LWC over Aura Components?
* **Performance:** LWC runs directly on standard web engines in browsers rather than relying on an heavy abstraction framework layer like Aura.
* **Standards-Based:** Leverages standard ECMAScript (ES6+) and modern DOM structures, making component development faster and easier to maintain.
* **Interoperability:** LWC components can seamlessly co-exist with older Aura components on the same page.

---

## 🛠️ LWC File Structure

Every LWC bundle consists of three core files:

1. **`placementHome.html` (HTML):** Defines the structural template, page layout, text, buttons, and data bindings.
2. **`placementHome.js` (JavaScript):** Contains client-side business logic, variable declarations, reactive state management, and event handler methods.
3. **`placementHome.js-meta.xml` (Metadata Config):** Configures component visibility, target locations (e.g., `lightning__HomePage`, `lightning__AppPage`), and Lightning App Builder permissions.

---

## 🧪 Hands-On Activities Completed

* **Part 3 (Hands-on Activity 1):** Created and deployed the initial `placementHome` component to Salesforce.
* **Part 4 (Hands-on Activity 2):** Implemented one-way data binding using curly braces `{}` to display student profile details (`Student Name`, `Roll Number`, `Department`) dynamically.
* **Part 5 (Hands-on Activity 3):** Added interactive event handling with a button click (`onclick={handleShowWelcome}`) to display dynamic dynamic welcome messaging.
* **Part 6 (Hands-on Activity 4):** Created an application status toggle button changing state from `Not Applied` to `Applied` strictly using client-side JavaScript.
* **Part 7 (Mini Project Dashboard Enhancement):** Designed the placement portal dashboard displaying key summary cards for:
  * **Today's Date**
  * **Welcome Student Header**
  * **Companies Registered (25)**
  * **Jobs Available (63)**
  * **Applications Submitted (5)**

---

## 🎯 What I Learned Today

<img width="1920" height="1020" alt="Screenshot 2026-07-31 152124" src="https://github.com/user-attachments/assets/21e302ae-5fcf-4c7d-a6c8-66bc9c47f3ce" />

1. **One-Way Data Binding:** How LWC automatically tracks property changes in JavaScript and re-renders HTML elements in real time.
2. **SLDS Grid Layouts:** Utilizing Salesforce Lightning Design System (`slds-grid`, `slds-box`, `slds-card`) to create clean, responsive metric dashboards.
3. **App Assignment & Deployment:** Deploying source code via SFDX and configuring custom Lightning Apps (`Placement Management`) and Home Pages in the Lightning App Builder.
