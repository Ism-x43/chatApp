# React Course Projects

This folder contains small projects and practice files created while learning React.

## Chatbot

`chatbot.html` is a simple React chat interface. It renders a starter conversation and lets a user add new messages to the chat.

### What it uses

- React and ReactDOM, loaded from a CDN
- Babel, so JSX can run directly in the browser
- React state (`useState`) to store the messages and current input
- `user.png` and `robot.png` for message icons

### How to run it

1. Open `chatbot.html` in a modern web browser.
2. Type a message in the text field.
3. Select **Send** to add it to the conversation.

No installation or build command is needed because the page loads its libraries from the internet.

### Current behavior and limitations

- Sending a message adds it as a user message only; it does not connect to an AI service or generate a chatbot reply.
- The initial conversation is hard-coded in `App`.
- The input is not cleared after a message is sent.
- Blank messages can be sent.

## Other files

- `react-basics.html` and `react-basics.js`: React practice examples.
- `user.png` and `robot.png`: icons used by the chatbot.
