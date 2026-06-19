# Uruski Lindsay UI Garden

A component library built with React, TypeScript, and Storybook.

## How to Run on localhost:8083

### Using Docker

1. Make sure Docker is running
2. Build the container:
   docker build -t uruski_lindsay_coding_assignment12 .
3. Run the container:
   docker run -p 8083:8083 uruski_lindsay_coding_assignment12
4. Open browser at http://127.0.0.1:8083

### Running Locally

1. Install dependencies:
   npm install --legacy-peer-deps
2. Start the app:
   npm start
3. Open browser at http://localhost:3000

## View Storybook

   npm run storybook

Open http://localhost:6006

## Run Tests

   npm test

## Components

- Button
- Label
- Text
- Table (header, row, cell, footer)
- Dropdown
- Radio Button
- Img
- Hero Image
- Card