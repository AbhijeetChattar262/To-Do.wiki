# Debugging Guide

## Table of Contents
1. [VS Code Debugger](#vs-code-debugger)
2. [Browser Debugger](#browser-debugger)
3. [React Dev Tools](#react-dev-tools)
4. [How to Debug Express App in Browser](#how-to-debug-express-app-in-browser)
5. [Using the `debugger` Keyword](#using-the-debugger-keyword)

## VS Code Debugger

### Setting Up Debugging for Node/Express
1. **Install Dependencies**:
    ```bash
    npm install ts-node typescript @types/node
    ```
2. **Configure `launch.json`**:
    - Open `.vscode/launch.json` (create if it doesn't exist).
    - Add the following configuration:
    ```json
    {
      "version": "0.2.0",
      "configurations": [
        {
          "type": "node",
          "request": "launch",
          "name": "Launch Server (ts-node)",
          "runtimeArgs": ["-r", "ts-node/register"],
          "args": ["${workspaceFolder}/src/server.ts"],
          "cwd": "${workspaceFolder}",
          "internalConsoleOptions": "openOnSessionStart",
          "skipFiles": ["<node_internals>/**"],
          "outFiles": ["${workspaceFolder}/**/*.js"],
          "sourceMaps": true
        }
      ]
    }
    ```
3. **Start Debugging**:
    - Go to the Run and Debug tab in VS Code (Ctrl + Shift + D).
    - Select "Launch Server (ts-node)" from the dropdown.
    - Press F5 or click the green play button to start debugging.
    - Set breakpoints in your TypeScript code and use the Debug Console to inspect variables and track execution flow.

### Setting Up Debugging for React
1. **Start the React App**:
    ```bash
    npm run dev
    ```
2. **Configure `launch.json`**:
    - Open `.vscode/launch.json` (create if it doesn't exist).
    - Add this configuration to attach VS Code to your React app running in Chrome:
    ```json
    {
      "version": "0.2.0",
      "configurations": [
        {
          "type": "chrome",
          "request": "launch",
          "name": "Launch Chrome against localhost",
          "url": "http://localhost:5173",
          "webRoot": "${workspaceFolder}/src"
        }
      ]
    }
    ```
3. **Start Debugging**:
    - Go to Run and Debug (Ctrl + Shift + D) in VS Code.
    - Select "Launch Chrome against localhost" from the dropdown.
    - Press F5 to start the debugger and open the app in Chrome.

## Browser Debugger

### Using Chrome DevTools
1. **Open Developer Tools**:
    - Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Opt+I` (Mac) in your browser.
2. **Console Tab**:
    - Check for any error messages or warnings.
3. **Sources Tab**:
    - Set breakpoints and step through your code.
4. **Network Tab**:
    - Inspect network requests and responses.
5. **Elements Tab**:
    - Inspect and modify the DOM and CSS.

### Debugging Typescript
1. **Set Breakpoints**:
    - Click on the line number in the Sources tab to set a breakpoint.
2. **Step Through Code**:
    - Use the step over, step into, and step out buttons to navigate through your code.
3. **Watch Variables**:
    - Add variables to the Watch panel to monitor their values during execution.

## React Dev Tools

### Installing React Developer Tools
1. **Install Extension**:
    - Available as a browser extension for Chrome and Firefox.
    - [Chrome Extension](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
    - [Firefox Extension](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)
2. **Inspect Components**:
    - Open React Developer Tools from the browser's Developer Tools.
    - View the component hierarchy, props, and state.
3. **Debugging**:
    - Use the tools to inspect and debug React components.
    - Check for any warnings or errors related to React components.

### Using React Developer Tools
1. **Component Tree**:
    - Navigate through the component tree to inspect individual components.
2. **Props and State**:
    - View and modify the props and state of selected components.
3. **Performance**:
    - Analyze the performance of your React application.

## How to Debug Express App in Browser

### Using Node.js Inspector
1. **Start Node.js with Inspector**:
    ```bash
    node --inspect-brk -r ts-node/register src/server.ts
    ```
2. **Open Chrome DevTools**:
    - Navigate to `chrome://inspect` in your Chrome browser.
    - Click on "Open dedicated DevTools for Node" to start debugging.
3. **Set Breakpoints**:
    - Set breakpoints in your server-side code and step through the execution.

### Using VS Code Debugger
1. **Configure `launch.json`**:
    - Use the same configuration as mentioned in the [VS Code Debugger](#vs-code-debugger) section.
2. **Start Debugging**:
    - Use VS Code's Run and Debug tab to start debugging your Express app.

### Inspecting Network Requests
1. **Network Tab in Chrome DevTools**:
    - Open the Network tab to inspect incoming and outgoing network requests.
    - Check the request payload, headers, and responses.
2. **Console Logs**:
    - Use `console.log` statements in your Express routes to log request and response details.

## Using the `debugger` Keyword

### How to Use the `debugger` Keyword

1. **Insert `debugger` Statement**:
    - Place the `debugger` keyword in your code where you want to pause execution.
    ```javascript
    function exampleFunction() {
        let x = 10;
        debugger; // Execution will pause here
        x += 20;
        return x;
    }
    ```

2. **Run Your Code**:
    - Start your application as usual.

3. **Open Developer Tools**:
    - If you are debugging in the browser, open Chrome DevTools (F12 or Ctrl+Shift+I).
    - If you are debugging in VS Code, start the debugger as described in the [VS Code Debugger](#vs-code-debugger) section.

4. **Execution Pauses**:
    - When the code execution reaches the `debugger` statement, it will pause, allowing you to inspect variables, step through code, and analyze the current state.

## Conclusion
Debugging is a critical part of the development process. By using the tools and techniques outlined in this guide, you can effectively debug both React and Express applications.