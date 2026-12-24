# JavaScript Calculator

A small scientific calculator in plain JavaScript.

- **Try it:** [javasriptcalculator.netlify.app](https://javasriptcalculator.netlify.app/)
- **Built in:** 2021, as a first JavaScript project

<img width="300" src="project_screenshot_mobile.jpg.jpg" alt="The calculator on a phone">

## What it can do

- Add, subtract, multiply, divide, brackets and powers
- Square root, percentage, `sin`, `cos` and `tan` in degrees, `log` and `ln`

## Run it

Download the project and open `index.html` in a browser. There is nothing to install. Bootstrap loads from the internet.

## Limits

- It works out the answer with `eval()`. That is fine here because you can only press the calculator's own buttons, but it should never be used on text from other people.
- Functions such as `sin` work on the number on screen, not on a longer sum.
