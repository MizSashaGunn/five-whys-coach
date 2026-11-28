# 5 Whys Coach

A guided 5 Whys: start with a problem, ask "why?" one step at a time, and get gentle coaching until you reach a root cause you can act on.

**Live page:** https://mizsashagunn.github.io/five-whys-coach/

![A finished chain of whys, with the root cause highlighted in blue](screenshot.png)

## What it does

- **Step 1:** describe the problem as a fact. You can start from an example, a blank page, or (with one click) a suspect you highlighted in the [Fishbone Maker](https://mizsashagunn.github.io/fishbone-maker/).
- **Step 2:** each answer becomes the next "why?" question. Mark answers **Checked with data** once you've confirmed them, so guesses stay visible.
- **Coaching tips** appear as you type, for example when an answer blames a person ("human error" is never a root cause), names a vague category like "training", or repeats the step above.
- **Step 3:** test the last answer with three questions. Would fixing it stop the problem? Can you change it? Does it point to a process, not a person?
- **Your result:** a headline that says "Root cause", "Likely root cause" (if any link is still a guess) or "Not the root cause yet". It shows the chain from problem to root cause, and a "read it back" check that runs from the root cause up to the problem with "so" between each step.
- Downloads the result as a picture or as text.

## How to use it

Open `index.html` in any browser. Nothing to install.

## Design

The style is clean and focused, matching the other quality tools: gray for the steps, blue only for the root cause, teal for the tool and its tips, and a headline that tells you where you stand. Text meets WCAG AA contrast in light and dark mode, the colours avoid red/green, and everything works by keyboard.

## Privacy

Your answers are saved only in your own browser (local storage), so they're still there when you come back. They're never sent anywhere. If you press **Use a suspect from my Fishbone Maker**, the page looks for suspects you marked in the Fishbone Maker in the same browser. It reads nothing until you press that button, and that also happens only on your device. The page has no account, cookies, analytics or tracking, loads nothing from other websites, and uses your device's built-in font. **Start over and erase it**, at the bottom of the page, deletes your saved answers.

The live site is hosted on GitHub Pages. GitHub may log visitors' IP addresses for security. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Credits

Made by Sasha Gunn. Built with [Claude](https://claude.ai).
Released under the [MIT License](LICENSE).
