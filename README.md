# Good Days: Margaret practice

Open `index.html` in a current desktop browser. For microphone input, serve the folder from localhost (for example, run `npx serve .` in this folder and open the shown localhost address) and allow microphone access. Some browsers do not expose speech recognition on `file://`. Text input works without microphone permission. Voice replies use the browser’s speech synthesis.

## Demo branches

- Patient: “Hi Margaret, I’m Sam. Would you like to tell me what’s on your mind? We can have tea first if you like.” Follow with a choice about taking time.
- Pressured: restart the page and say “Come on, you have to get in the shower now.”
- Distress handoff: restart and say “I’m overwhelmed and I can’t do this.”
- Finish with the button or say “I’d like feedback.”

The response logic and conversation memory are in the page’s JavaScript. There is no backend and no account. See `design-note.md` for design choices, limitations, cost and the three-minute demo rundown.
