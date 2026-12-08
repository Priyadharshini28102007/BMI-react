# Ex06 BMI Calculator
## Date: 7/12/26
## Register no: 212225040318

## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS

### STEP 1: Initialize React Project

<li>Create a new React app using create-react-app.</li>
<li>Install React Router using:</li>
npm install react-router-dom

### STEP 2: Set Up Routing

Create routing structure with react-router-dom:

<li>Home route (/) – Intro or Navigation</li>

<li>BMI Calculator route (/bmi)</li>

<li>Result route (/result)</li>

### STEP 3: Design the BMI Form Page

<li>Create a form to accept Height (in cm or m) and Weight (in kg).</li>

<li>On form submit, navigate to the result page with entered values via URL query params or context/state.</li>

## STEP 4: Handle Input Validation

<li>Check if height and weight are valid numbers.</li>

<li>Optionally, show error messages for invalid inputs.</li>

### STEP 5: Perform BMI Calculation

<li>In the result component:

<li>Extract height and weight from the route (URL or passed state).</li>

<li>Apply the BMI formula:</li>

![image](https://github.com/user-attachments/assets/ec785506-c96b-489e-8783-fb1a5d36101a)
​
 
<li>Convert height from cm to m if needed.</li></li>

### STEP 6: Display Result

<li>Show calculated BMI.</li>

<li>Show category based on BMI range:

<li>Underweight, Normal, Overweight, Obese, etc.</li></li>

### STEP 7: Navigation Options

<li>Provide a button to go back to the BMI form to calculate again.</li>

### STEP 8: Enhancements

<li>Add styling using CSS or Tailwind.</li>

## PROGRAM
App.css
```

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #74ebd5, #9face6);
}

.container {
  width: 350px;
  margin: 100px auto;
  padding: 30px;
  text-align: center;
  background: white;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

h1 {
  color: #333;
}

input {
  width: 90%;
  padding: 12px;
  margin: 10px 0;
  border: 1px solid #ccc;
  border-radius: 8px;
}

button {
  padding: 12px 20px;
  margin-top: 15px;
  background: #5267d9;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background: #3549b5;
}

@media (max-width: 500px) {
  .container {
    width: 80%;
    margin: 60px auto;
  }
}
```
App.js
```

import React, { useState } from "react";
import { BrowserRouter, Routes, Route, useNavigate } from "react-router-dom";
import "./App.css";

function Home() {
  const navigate = useNavigate();

  return (
    <div className="container">
      <h1>BMI Calculator</h1>
      <p>Check your Body Mass Index easily!</p>
      <button onClick={() => navigate("/bmi")}>
        Get Started
      </button>
    </div>
  );
}

function BMI() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [error, setError] = useState("");
  const navigate = useNavigate();

  function calculateBMI(e) {
    e.preventDefault();

    const h = Number(height);
    const w = Number(weight);

    if (h <= 0 || w <= 0 || !height || !weight) {
      setError("Please enter valid height and weight!");
      return;
    }

    const bmi = w / ((h / 100) ** 2);

    navigate("/result", {
      state: { bmi: bmi.toFixed(2) }
    });
  }

  return (
    <div className="container">
      <h1>BMI Calculator</h1>

      <form onSubmit={calculateBMI}>
        <input
          type="number"
          placeholder="Height (cm)"
          value={height}
          onChange={(e) => setHeight(e.target.value)}
        />

        <input
          type="number"
          placeholder="Weight (kg)"
          value={weight}
          onChange={(e) => setWeight(e.target.value)}
        />

        <button type="submit">Calculate BMI</button>
      </form>

      <p>{error}</p>
    </div>
  );
}

function Result() {
  const navigate = useNavigate();
  const location = useNavigate;
  const state = window.history.state?.usr;
  const bmi = state?.bmi;

  let category = "";

  if (bmi) {
    const value = Number(bmi);

    if (value < 18.5) category = "Underweight";
    else if (value < 25) category = "Normal Weight";
    else if (value < 30) category = "Overweight";
    else category = "Obese";
  }

  return (
    <div className="container">
      <h1>Your BMI Result</h1>
      {bmi ? (
        <>
          <h2>BMI: {bmi}</h2>
          <h3>Category: {category}</h3>
        </>
      ) : (
        <p>Please calculate your BMI first.</p>
      )}

      <button onClick={() => navigate("/bmi")}>
        Calculate Again
      </button>
    </div>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/bmi" element={<BMI />} />
        <Route path="/result" element={<Result />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```


## OUTPUT
![alt text](<Screenshot 2026-12-08 213534.png>)

![alt text](<Screenshot 2026-12-08 213552.png>)

## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
