# Practical No. 4

## Title

**Introduction to Angular Framework – Creating and Running a Basic Angular Application**

---

## Aim

To understand the Angular framework, set up the development environment, create a basic Angular application using Angular CLI, and run it on a local development server.

---

## Objectives

1. To understand the basics of Angular framework and its architecture.
2. To install and configure the Angular development environment (Node.js, npm, Angular CLI).
3. To create a new Angular project using Angular CLI.
4. To understand the default project structure of an Angular application.
5. To modify the default component and observe the output in the browser.
6. To run the Angular application using the `ng serve` command.

---

## Software / Tools Required

| Sr. No. | Software / Tool        | Purpose                                      |
|---------|------------------------|----------------------------------------------|
| 1       | Node.js (v18 or above) | JavaScript runtime for running Angular CLI    |
| 2       | npm (Node Package Manager) | To install Angular CLI and project dependencies |
| 3       | Angular CLI             | Command-line tool to create and manage Angular projects |
| 4       | Visual Studio Code      | Code editor for writing and editing Angular code |
| 5       | Google Chrome / Edge    | Web browser to view the Angular application   |
| 6       | Windows 10/11 OS        | Operating system                              |

---

## Theory

### What is Angular?

Angular is a **free and open-source front-end web application framework** developed and maintained by Google. It is used to build **Single Page Applications (SPAs)** — web applications that load a single HTML page and dynamically update content without refreshing the entire page. Angular uses **TypeScript** as its primary programming language, which is a superset of JavaScript that adds static typing and other features. Angular follows a **component-based architecture**, where the entire application is divided into small, reusable pieces called components.

### What is Node.js?

Node.js is a **JavaScript runtime environment** that allows JavaScript code to run outside the browser, i.e., on the server or on your local machine. Angular CLI is built on top of Node.js, so it is required to install and run Angular projects. Node.js also comes with **npm** (Node Package Manager), which is used to download and manage libraries and packages needed by Angular.

### What is npm?

npm stands for **Node Package Manager**. It is the default package manager for Node.js. npm is used to:
- Install Angular CLI globally on your machine.
- Install all the dependencies (libraries) required by an Angular project.
- Run scripts defined in the `package.json` file.

When you create an Angular project, npm automatically downloads and installs all the required packages into a folder called `node_modules`.

### What is Angular CLI?

Angular CLI stands for **Angular Command Line Interface**. It is a powerful command-line tool provided by the Angular team to make development easier. With Angular CLI, you can:
- Create a new Angular project with a proper folder structure.
- Generate components, services, modules, and other building blocks.
- Run the development server to test the application.
- Build the application for production deployment.

The Angular CLI simplifies many complex tasks and saves a lot of time during development.

---

## Procedure

### Step 1: Install Node.js

1. Open your web browser and go to the official Node.js website: **https://nodejs.org**
2. Download the **LTS (Long Term Support)** version of Node.js for Windows.
3. Run the downloaded installer (`.msi` file).
4. Follow the installation wizard:
   - Accept the license agreement.
   - Choose the default installation path.
   - Ensure that **"Add to PATH"** option is checked.
   - Click **Install** and wait for the installation to complete.
5. Click **Finish** to close the installer.

### Step 2: Verify Node.js and npm Installation

1. Open **Command Prompt** or **PowerShell**.
2. Run the following commands to verify the installation:

```
node -v
```

**Expected Output:**
```
v18.x.x   (or any version 18 or above)
```

```
npm -v
```

**Expected Output:**
```
9.x.x   (or a compatible version)
```

If both commands display version numbers, Node.js and npm are installed successfully.

### Step 3: Install Angular CLI

1. Open **Command Prompt** or **PowerShell**.
2. Run the following command to install Angular CLI globally:

```
npm install -g @angular/cli
```

3. Wait for the installation to complete. This may take a few minutes.
4. Verify the installation by running:

```
ng version
```

**Expected Output:**
```
Angular CLI: 17.x.x   (or the installed version)
```

This confirms that Angular CLI is installed successfully.

### Step 4: Create a New Angular Application

1. Open **Command Prompt** or **PowerShell**.
2. Navigate to the desired directory where you want to create the project:

```
cd C:\collage lab work\6th sem\WE\lab 4
```

3. Run the following command to create a new Angular project:

```
ng new my-angular-app
```

4. During creation, the CLI will ask:
   - **Would you like to add Angular routing?** → Type **Yes** and press Enter.
   - **Which stylesheet format would you like to use?** → Select **CSS** and press Enter.

5. Wait for the project to be created and all dependencies to be installed. This may take a few minutes.

### Step 5: Navigate to the Project Directory

```
cd my-angular-app
```

### Step 6: Run the Angular Application

1. Run the following command to start the development server:

```
ng serve
```

2. Wait for the compilation to complete. You will see output similar to:

```
✔ Compiled successfully.
** Angular Live Development Server is listening on localhost:4200 **
```

3. Open your web browser and go to:

```
http://localhost:4200
```

4. You will see the **default Angular welcome page** with the Angular logo and helpful links.

---

## Project Structure Explanation

After creating the Angular project, the following folder structure is generated:

```
my-angular-app/
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.css
│   │   ├── app.component.spec.ts
│   │   ├── app.module.ts
│   │   └── app-routing.module.ts
│   ├── assets/
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── angular.json
├── package.json
├── tsconfig.json
└── node_modules/
```

### Explanation of Important Files and Folders

#### `src/` (Source Folder)
This is the main folder that contains all the source code of the Angular application. All the application logic, templates, styles, and assets are stored here.

#### `src/app/` (Application Folder)
This folder contains the main application code. All components, services, and modules are organized inside this folder.

#### `src/app/app.component.ts` (Component TypeScript File)
This is the **main component** file of the application. It contains the TypeScript class that defines the logic and data for the root component.

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'my-angular-app';
}
```

**Explanation:**
- `@Component` is a **decorator** that tells Angular this class is a component.
- `selector: 'app-root'` defines the HTML tag used to display this component.
- `templateUrl` points to the HTML template file.
- `styleUrls` points to the CSS file for styling.
- `title` is a property that can be used in the HTML template.

#### `src/app/app.component.html` (Component HTML Template)
This file contains the **HTML template** for the root component. It defines what is displayed on the screen. By default, it contains the Angular welcome page content.

#### `src/app/app.module.ts` (Root Module)
This is the **root module** of the Angular application. It tells Angular how to assemble the application.

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

**Explanation:**
- `declarations` lists all the components that belong to this module.
- `imports` lists other modules needed by this module.
- `bootstrap` tells Angular which component to load first when the application starts.

#### `angular.json` (Angular Configuration File)
This is the **main configuration file** for the Angular project. It contains settings for:
- Build options (output path, assets, styles, scripts)
- Development server configuration
- Testing configuration
- Project-level settings

---

## Component Modification

### Modifying the HTML Template

To customize the application, we will modify the `app.component.html` file.

1. Open the file `src/app/app.component.html` in Visual Studio Code.
2. **Delete all the existing content** in the file.
3. Replace it with the following code:

```html
<h1>Welcome to Angular Practical</h1>
<p>This is my first Angular application.</p>
```

4. **Save the file** (Press `Ctrl + S`).

### What Happens After Saving?

When you save the file, the following happens automatically:

1. **Angular CLI detects the change** — The `ng serve` command runs a **live development server** that watches for any file changes.
2. **Automatic recompilation** — Angular CLI automatically recompiles the modified files.
3. **Browser auto-refresh** — The browser automatically refreshes and displays the updated content without needing to manually reload the page.

This feature is called **Live Reload** or **Hot Reload**, and it makes development faster and more efficient.

---

## Output

After modifying the `app.component.html` file and saving it, the browser at `http://localhost:4200` displays:

### Browser Output:

---

**Welcome to Angular Practical**

This is my first Angular application.

---

**Explanation of the Output:**
- The `<h1>` tag displays the heading **"Welcome to Angular Practical"** in large, bold text.
- The `<p>` tag displays the paragraph **"This is my first Angular application."** in normal text below the heading.
- The page has a clean, simple layout with the content rendered by Angular's component system.
- The content is rendered inside the `<app-root>` tag in the `index.html` file, which is the entry point of the Angular application.

---

## Questions and Answers

### Q1. What is Angular?

**Answer:** Angular is a free and open-source front-end web application framework developed by Google. It is used to build Single Page Applications (SPAs) where the web page does not reload entirely when the user navigates between different views. Angular uses TypeScript as its programming language and follows a component-based architecture, where the application is divided into small, reusable components. Each component has its own HTML template, CSS styling, and TypeScript logic.

---

### Q2. Why are Node.js and npm required for Angular?

**Answer:** Node.js and npm are required for Angular for the following reasons:

- **Node.js** provides the JavaScript runtime environment needed to run Angular CLI and other development tools on your local machine. Without Node.js, Angular CLI cannot function.
- **npm (Node Package Manager)** is used to install Angular CLI globally and to download all the libraries and packages (dependencies) that an Angular project needs. When you run `npm install`, it reads the `package.json` file and downloads all required packages into the `node_modules` folder.

In short, Node.js acts as the engine, and npm acts as the tool to manage all the software packages needed by Angular.

---

### Q3. What is Angular CLI?

**Answer:** Angular CLI (Command Line Interface) is a command-line tool provided by the Angular team to simplify Angular development. It helps developers perform common tasks quickly without manual configuration. Some important commands are:

| Command          | Purpose                                    |
|------------------|--------------------------------------------|
| `ng new`         | Creates a new Angular project              |
| `ng serve`       | Starts the development server              |
| `ng generate`    | Generates components, services, modules, etc. |
| `ng build`       | Builds the application for production      |
| `ng test`        | Runs unit tests                            |

Angular CLI saves time by automating repetitive tasks and ensuring that the project follows best practices.

---

### Q4. What is a component in Angular?

**Answer:** A component is the **basic building block** of an Angular application. Every Angular application is made up of one or more components. A component controls a part of the user interface (UI) and consists of three main parts:

1. **Template (HTML file)** — Defines the structure and layout of the UI.
2. **Class (TypeScript file)** — Contains the logic, data, and behavior of the component.
3. **Styles (CSS file)** — Defines the appearance and styling of the component.

For example, the root component of an Angular application has:
- `app.component.html` — the template
- `app.component.ts` — the class
- `app.component.css` — the styles

Components can be nested inside each other to build complex user interfaces.

---

### Q5. What is the use of the `ng serve` command?

**Answer:** The `ng serve` command is used to **compile and run the Angular application** on a local development server. When you run this command:

1. It compiles all the TypeScript files into JavaScript.
2. It bundles all the files together.
3. It starts a local web server (by default on `http://localhost:4200`).
4. It watches for any changes in the source files.
5. If any file is modified and saved, it automatically recompiles and refreshes the browser.

This makes the development process fast and efficient because you can see changes in real-time without manually restarting the server.

---

## Conclusion

In this practical, we successfully:

1. Understood the basics of Angular framework, Node.js, npm, and Angular CLI.
2. Installed Node.js and npm on the system and verified the installation using terminal commands.
3. Installed Angular CLI globally using the `npm install -g @angular/cli` command.
4. Created a new Angular application named `my-angular-app` using the `ng new` command.
5. Explored and understood the default project structure generated by Angular CLI, including important files like `app.component.ts`, `app.component.html`, `app.module.ts`, and `angular.json`.
6. Modified the `app.component.html` file to display a custom message.
7. Ran the application using the `ng serve` command and observed the output in the browser at `http://localhost:4200`.

Through this practical, we learned that Angular is a powerful framework for building modern web applications. The Angular CLI simplifies the development process by automating project creation, code generation, and serving the application. The component-based architecture of Angular makes it easy to build and maintain large-scale applications.

---

*Prepared for B.Tech Practical Record Submission*
