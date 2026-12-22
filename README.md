# Text Translator 🌍

## About the Project

Text Translator is a simple, user-friendly web application that allows users to translate text from one language to another.

The application provides a text input area, source and target language selection, and a translation output section. It uses the MyMemory Translation API to generate translations.

Users can also copy translated text and manage their previous translations through the Translation History feature.

## Features

- Translate text between multiple languages.
- Automatic source-language detection (if supported by the implementation).
- Support for English, Kannada, Hindi, Telugu, Tamil, French, German, Spanish, and Japanese.
- Display translated text separately.
- Copy translated text to the clipboard.
- Clear input and output text.
- Save translation history using browser localStorage.
- View previous translations.
- Delete individual history entries.
- Clear all translation history.
- Simple and responsive user interface.

## Technologies Used

- React.js
- Vite
- JavaScript
- CSS
- Node.js
- Express.js
- MyMemory Translation API
- Browser localStorage

## Project Structure

```text
Wizori project/
├── public/
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## How to Run the Project

### Prerequisites

- Node.js
- npm
- Visual Studio Code

### Installation

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd "Wizori project"
```

3. Install dependencies:

```bash
npm install
```

### Start the Application

Run the following command:

```bash
npm run dev
```

This starts the backend server and Vite frontend together.

Open the local URL displayed in the terminal, usually:

http://localhost:5173/

## How to Use

1. Open the Text Translator application.
2. Enter or paste the text you want to translate.
3. Select the source language or Auto Detect.
4. Select your desired target language.
5. Click the Translate button.
6. View the translated output.
7. Copy the translated text if required.
8. Visit Translation History to access previous translations.

## What I Learned

While building this project, I learned:

- Creating a web application using React and Vite.
- Designing a simple and responsive user interface.
- Integrating a third-party translation API.
- Connecting a React frontend with a Node.js and Express backend.
- Handling API requests and responses.
- Managing application state using React.
- Storing and retrieving data using localStorage.
- Handling errors and debugging API integration issues.
- Using Git and GitHub for version control.

## Future Improvements

- Improve translation accuracy for regional languages.
- Add text-to-speech functionality.
- Support voice input.
- Add more languages.
- Improve translation history management.

## Conclusion

This project helped me understand the complete process of building a web application, integrating an external API, managing data, debugging errors, and maintaining source code using GitHub.