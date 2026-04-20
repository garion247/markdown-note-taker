# Markdown Note Taker

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-green.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

A simple command-line tool for creating and organizing markdown notes.

## Features

- Create notes with titles that auto-generate filenames
- Notes saved in clean Markdown format
- Lightweight with no external dependencies

## Prerequisites

- [Node.js](https://nodejs.org/) version 18 or higher

## Installation

Clone the repository and navigate into the project directory:

```bash
git clone https://github.com/YOUR_USERNAME/markdown-note-taker.git
cd markdown-note-taker
```

Replace `YOUR_USERNAME` with your GitHub username. You will push the repository to GitHub in Task 6.

## Usage

Open a terminal and start a Node.js interactive session:

```bash
node
```

Then import and call the function:

```javascript
const { createNote } = require("./app");
createNote("Meeting Notes", "Discussed project timeline and deliverables.");
```

This creates a file named `meeting-notes.md` in the current directory containing the body text you provided. Exit the session when done:

```javascript
.exit
```

## Project Structure

The repository is organized as follows:

```
markdown-note-taker/
├── app.js              # Main application logic
├── README.md           # Project documentation
├── LICENSE             # MIT License
├── CONTRIBUTING.md     # Contribution guidelines
└── .gitignore          # Git ignore rules
```

You will create `LICENSE`, `CONTRIBUTING.md`, and `.gitignore` in Tasks 3, 4, and 5.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request. It covers the code of conduct, how to report bugs, suggest features, and submit changes.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text. MIT allows anyone to use, modify, and distribute the code as long as the original copyright notice is included.

## Acknowledgments

- Built as part of the GH-900 GitHub Fundamentals course
- Inspired by the need for simple note-taking tools
