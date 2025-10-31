# React Course for JavaScript Beginners

Welcome to this comprehensive React course designed for complete beginners! This course teaches you both JavaScript fundamentals and React from the ground up, guiding you through building modern web applications using React, one of the most popular JavaScript libraries for creating user interfaces. No prior programming experience required!

**Powered and Sponsored by GDG OC Kabarak Leads 2024/2025**

## Table of Contents

- [Prerequisites](#prerequisites)
- [Course Overview](#course-overview)
- [Weekly Milestones](#weekly-milestones)
- [Installation and Setup](#installation-and-setup)
- [Key React Concepts](#key-react-concepts)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Course Lessons](#course-lessons)
- [Resources](#resources)

## Prerequisites

Before starting this course, you only need:

- **Basic Computer Skills**: Comfortable using a computer and web browser
- **Node.js and npm**: Installed on your system (Node.js version 14+ recommended) - we'll help you install this!
- **Basic Command Line Knowledge**: We'll teach you what you need to know

**No prior programming experience required!** This course teaches you JavaScript from the ground up before diving into React.

## ES6 Features Refresher

Since React heavily utilizes modern JavaScript (ES6+), let's quickly review the key ES6 features you'll encounter throughout this course. These features make React code more concise and readable.

### Arrow Functions

Arrow functions provide a shorter syntax for writing functions and automatically bind `this`:

```javascript
// Traditional function
function greet(name) {
  return `Hello, ${name}!`;
}

// Arrow function
const greet = (name) => `Hello, ${name}!`;

// Arrow function with multiple lines
const greet = (name) => {
  const message = `Hello, ${name}!`;
  return message;
};

// In React components
const Button = () => {
  return <button>Click me</button>;
};
```

**Key difference**: Arrow functions don't have their own `this` context, making them ideal for event handlers and callbacks in React.

### Destructuring

Destructuring allows you to extract values from arrays or objects into variables:

```javascript
// Object destructuring
const person = { name: 'Alice', age: 25 };
const { name, age } = person;
console.log(name); // 'Alice'

// Array destructuring
const colors = ['red', 'green', 'blue'];
const [firstColor, secondColor] = colors;
console.log(firstColor); // 'red'

// In React - destructuring props
function UserCard({ name, age, email }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
    </div>
  );
}

// Destructuring state
const [count, setCount] = useState(0);
```

### Template Literals

Template literals use backticks (`) and allow embedded expressions:

```javascript
const name = 'Alice';
const greeting = `Hello, ${name}! Welcome to React.`;
console.log(greeting); // "Hello, Alice! Welcome to React."

// Multi-line strings
const html = `
  <div>
    <h1>${name}</h1>
    <p>This is a multi-line string</p>
  </div>
`;
```

### Modules (Import/Export)

ES6 modules allow you to organize code into reusable pieces:

```javascript
// Exporting (in utils.js)
export const add = (a, b) => a + b;
export const multiply = (a, b) => a * b;

// Default export
export default function greet(name) {
  return `Hello, ${name}!`;
}

// Importing
import { add, multiply } from './utils';
import greet from './utils';

// In React
import React, { useState, useEffect } from 'react';
import { BrowserRouter as Router } from 'react-router-dom';
```

### Let and Const vs Var

`let` and `const` provide block-scoped variables, unlike `var`:

```javascript
// var is function-scoped
if (true) {
  var message = 'Hello'; // Accessible outside the block
}
console.log(message); // 'Hello'

// let and const are block-scoped
if (true) {
  let message = 'Hello'; // Only accessible inside this block
  const PI = 3.14159;   // Constant, cannot be reassigned
}
console.log(message); // ReferenceError
console.log(PI);       // ReferenceError
```

**Use `const` by default, `let` when you need to reassign, avoid `var`**.

### Spread Operator

The spread operator (`...`) allows you to expand arrays or objects:

```javascript
// Array spreading
const numbers = [1, 2, 3];
const moreNumbers = [...numbers, 4, 5]; // [1, 2, 3, 4, 5]

// Object spreading
const user = { name: 'Alice', age: 25 };
const updatedUser = { ...user, email: 'alice@example.com' };

// In React - copying state
const [todos, setTodos] = useState([]);
const addTodo = (newTodo) => {
  setTodos([...todos, newTodo]);
};
```

### Default Parameters

Functions can have default parameter values:

```javascript
// Default parameters
function greet(name = 'Guest') {
  return `Hello, ${name}!`;
}

console.log(greet());        // 'Hello, Guest!'
console.log(greet('Alice')); // 'Hello, Alice!'

// In React components
function Button({ text = 'Click me', onClick = () => {} }) {
  return <button onClick={onClick}>{text}</button>;
}
```

### Classes

ES6 classes provide a cleaner syntax for creating objects and inheritance:

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, I'm ${this.name}`;
  }
}

const alice = new Person('Alice', 25);
console.log(alice.greet()); // 'Hello, I'm Alice'

// React class components (less common now, but good to understand)
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

## Course Overview

This course covers:

- Setting up a React development environment
- Understanding React components and JSX
- Managing state and props
- Working with React Hooks
- Building interactive user interfaces
- Best practices and project organization

Each lesson builds upon the previous one, starting from basic concepts and progressing to advanced topics.

**Course Structure**: This is a **one-week intensive course** designed to take you from JavaScript basics to building complete React applications. The course is divided into 7 daily milestones with clear learning objectives and practical coding exercises.

## Weekly Milestones

This course is designed to be completed in **one week**, with clear daily milestones to track your progress. Each day builds upon the previous day's knowledge, ensuring a structured learning path from JavaScript basics to React mastery.

### Day 1: JavaScript Fundamentals
Learn the core building blocks of programming with JavaScript.

**Daily Objectives:**
- ✅ Understand variables (var, let, const) and data types
- ✅ Learn operators (arithmetic, comparison, logical)
- ✅ Master control flow (if/else, loops, switch statements)
- ✅ Practice basic input/output and console logging
- ✅ Understand basic error handling
- ✅ Install Node.js and set up development environment

**By end of Day 1**: Solid understanding of JavaScript fundamentals and working development setup.

### Day 2: JavaScript Functions and Data Structures
Master functions and work with complex data structures.

**Daily Objectives:**
- ✅ Learn function declaration, expressions, and arrow functions
- ✅ Understand parameters, arguments, and return values
- ✅ Master arrays: creation, methods, iteration
- ✅ Learn objects: properties, methods, and object literals
- ✅ Practice array and object manipulation
- ✅ Understand scope and closures basics

**By end of Day 2**: Ability to write reusable functions and work with complex data structures.

### Day 3: JavaScript DOM and ES6 Features
Connect JavaScript to web pages and learn modern JavaScript features.

**Daily Objectives:**
- ✅ Understand HTML/CSS/JavaScript relationship
- ✅ Learn DOM selection and manipulation
- ✅ Master event listeners and handlers
- ✅ Practice ES6 features (template literals, destructuring, spread operator)
- ✅ Learn modern variable declarations and scoping
- ✅ Understand modules and imports/exports

**By end of Day 3**: Ability to interact with web pages and use modern JavaScript features.

### Day 4: Introduction to React
Enter the world of React and create your first components.

**Daily Objectives:**
- ✅ Understand what React is and why it's useful
- ✅ Set up your first React project with Vite
- ✅ Learn JSX syntax and expressions
- ✅ Create and render function components
- ✅ Understand component structure and composition
- ✅ Practice basic component styling

**By end of Day 4**: Working React development environment and ability to create basic components.

### Day 5: React Props and State
Master data flow and dynamic content in React.

**Daily Objectives:**
- ✅ Learn props: passing data to components
- ✅ Practice prop destructuring and default props
- ✅ Master useState hook for component state
- ✅ Understand state vs props differences
- ✅ Build interactive components with state
- ✅ Practice component communication patterns

**By end of Day 5**: Ability to create dynamic, data-driven React components.

### Day 6: React Events and Effects
Add interactivity and manage side effects in React applications.

**Daily Objectives:**
- ✅ Learn React event handling syntax
- ✅ Master form controls and user input
- ✅ Understand useEffect hook for side effects
- ✅ Practice API calls and data fetching
- ✅ Learn component lifecycle concepts
- ✅ Build complex interactive forms

**By end of Day 6**: Ability to handle user interactions and manage asynchronous operations.

### Day 7: Advanced React and Complete Application
Combine all concepts to build a full-featured React application.

**Daily Objectives:**
- ✅ Learn conditional rendering and dynamic lists
- ✅ Master advanced state management patterns
- ✅ Understand React best practices and patterns
- ✅ Plan and architect a complete application
- ✅ Implement multiple features and components
- ✅ Test, debug, and deploy your application

**By end of Day 7**: Complete React application built and deployed, showcasing full-stack JavaScript skills.

### Weekly Schedule Tips

- **Daily Time Commitment**: 2-4 hours per day
- **Practice First**: Always code along with the examples
- **Build Projects**: Create small projects each day to reinforce learning
- **Review Code**: Spend time reviewing and refactoring your code
- **Ask Questions**: Join communities or forums for help when stuck
- **Take Breaks**: Learning is more effective with regular breaks

### Progress Tracking

- [ ] Day 1: JavaScript Fundamentals
- [ ] Day 2: JavaScript Functions and Data Structures
- [ ] Day 3: JavaScript DOM and ES6 Features
- [ ] Day 4: Introduction to React
- [ ] Day 5: React Props and State
- [ ] Day 6: React Events and Effects
- [ ] Day 7: Advanced React and Complete Application

## Installation and Setup

### Step 1: Verify Node.js and npm Installation

First, ensure you have Node.js and npm installed:

```bash
node --version
npm --version
```

If not installed, download and install Node.js from [nodejs.org](https://nodejs.org/).

### Step 2: Create a New React Project with Vite

Vite is a modern build tool that provides a fast development experience. We'll use it to create our React projects.

Open your terminal and navigate to your desired project directory, then run:

```bash
npm create vite@latest my-first-react-app -- --template react
```

This command will:

1. Download the latest version of Vite's create app tool
2. Create a new directory called `my-first-react-app`
3. Set up a React project with the official React template
4. Install all necessary dependencies

### Step 3: Navigate to Your Project Directory

```bash
cd my-first-react-app
```

### Step 4: Start the Development Server

```bash
npm run dev
```

This will start the development server. You should see output similar to:

```
Vite dev server running at:
  > Local:    http://localhost:5173/
  > Network:  http://192.168.1.100:5173/
```

Open your browser and navigate to `http://localhost:5173/` to see your React app running!

### Step 5: Explore the Project Structure

After running `npm create vite@latest`, you'll have the following structure:

```
my-first-react-app/
├── node_modules/          # Dependencies
├── public/                # Static assets
│   └── vite.svg
├── src/                   # Source code
│   ├── App.css           # App component styles
│   ├── App.jsx           # Main App component
│   ├── index.css         # Global styles
│   ├── main.jsx          # Entry point
│   └── assets/           # Static assets for components
├── index.html            # HTML template
├── package.json          # Project configuration and dependencies
├── vite.config.js        # Vite configuration
└── README.md             # Project documentation
```

### Step 6: Understanding the Key Files

- **`package.json`**: Contains project metadata, dependencies, and scripts
- **`vite.config.js`**: Configuration for Vite build tool
- **`index.html`**: The single HTML file that serves as the entry point
- **`src/main.jsx`**: The JavaScript entry point that renders your React app
- **`src/App.jsx`**: The main React component

### Step 7: Installing Additional Dependencies (Optional)

As you progress through the course, you might need additional packages. Install them using:

```bash
npm install package-name
```

## Key React Concepts

### Components

React applications are built using **components** - reusable pieces of UI. Components can be:

- **Function Components**: Modern, preferred way to write components
- **Class Components**: Traditional way, still used in some legacy code

```jsx
// Function Component
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Class Component
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

### JSX (JavaScript XML)

JSX is a syntax extension for JavaScript that allows you to write HTML-like code in your JavaScript files. It's not required but makes React code more readable.

```jsx
const element = <h1>Hello, World!</h1>;
```

### Props (Properties)

Props are how data is passed from parent components to child components. They are read-only.

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Usage
<Greeting name="Alice" />
```

### State

State represents data that can change over time. In modern React, we use Hooks to manage state.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Hooks

Hooks are functions that let you "hook into" React state and lifecycle features from function components.

Common hooks:
- `useState`: Manage component state
- `useEffect`: Handle side effects
- `useContext`: Access context values
- `useReducer`: Manage complex state logic

### Event Handling

React handles events differently from vanilla JavaScript:

```jsx
function Button() {
  function handleClick() {
    alert('Button clicked!');
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

### Conditional Rendering

Show different content based on conditions:

```jsx
function Greeting(props) {
  if (props.isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please sign in.</h1>;
}
```

### Lists and Keys

When rendering lists, each item needs a unique `key` prop:

```jsx
function TodoList(props) {
  const todos = props.todos;
  const listItems = todos.map((todo) =>
    <li key={todo.id}>{todo.text}</li>
  );

  return <ul>{listItems}</ul>;
}
```

## Project Structure

A well-organized React project typically follows this structure:

```
src/
├── components/          # Reusable UI components
│   ├── Button/
│   │   ├── Button.jsx
│   │   └── Button.css
│   └── Header/
│       ├── Header.jsx
│       └── Header.css
├── pages/               # Page-level components
├── hooks/               # Custom hooks
├── utils/               # Utility functions
├── context/             # React context providers
├── assets/              # Images, icons, etc.
├── styles/              # Global styles, variables
├── App.jsx
├── main.jsx
└── index.css
```

## Getting Started

1. Follow the installation steps above to create your first React app
2. Open the project in your code editor
3. Start the development server with `npm run dev`
4. Begin exploring the code in `src/App.jsx`
5. Make small changes and see them reflected in the browser

## Course Lessons

### Lesson 1: Your First Component
- Creating and rendering components
- Understanding JSX
- Component composition

### Lesson 2: Props and State
- Passing data with props
- Managing state with useState
- Component communication

### Lesson 3: Event Handling
- Adding interactivity
- Handling user input
- Form controls

### Lesson 4: Lifecycle and Effects
- useEffect hook
- Component lifecycle
- Side effects management

### Lesson 5: Lists and Conditional Rendering
- Rendering dynamic lists
- Conditional UI
- Keys in React

### Lesson 6: Building a Complete App
- Combining concepts
- State management
- Best practices

## Resources

- [Official React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [MDN Web Docs - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## Next Steps

After completing this course, consider exploring:

- **React Router**: For multi-page applications
- **State Management**: Redux, Zustand, or Context API
- **Testing**: Jest and React Testing Library
- **TypeScript**: Adding type safety to React apps
- **Next.js**: Full-stack React framework

Happy coding! 🚀
