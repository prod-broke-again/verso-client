# Review an agent’s work in Verso

An update broke the spending chart and pushed cards off the mobile screen in SubPulse, a sample project. The recording shows DeepSeek Flash working in a local folder in Verso on macOS.

[30-second overview](../../assets/work/en/Verso-30s.mp4) · [Start your own session](getting-started.md)

## 1. Which files did the agent read?

Choose **Work**, select the project and describe what went wrong. Include a concrete check. Here the page must fit a 390-pixel screen.

Expand **Explored** in chat to see what the agent checked. The **Files** tab on the right lists the four project files. The agent reads the page markup, styles, chart code and sample data to trace the two bugs.

![Expanded file activity in chat](../../assets/work/en/files.webp)

[Watch the 7-second clip](../../assets/work/en/files.mp4) · [Open the full window](../../assets/work/en/files.png)

## 2. Why did the chart disappear?

The data moved from `response.expenses` to `response.data.expenses`. The script kept reading the old field. A separate CSS rule forced two fixed-width columns onto a narrow screen.

[Inspect the diagnosis](../../assets/work/en/diagnosis.png)

Open the change in chat. The red line in `report.js` shows the previous path and the green line shows the fix. In `layout.css`, a responsive grid replaces the fixed columns. Compare the edits with the task list below chat.

![Reviewing code changes](../../assets/work/en/changes.webp)

[Watch the 7-second clip](../../assets/work/en/changes.mp4) · [Inspect both edits](../../assets/work/en/changes.png)

## 3. What would approval do?

Open the **Map** tab to follow the work and locate both edits. The agent needs permission to run a command. Check the command and its working directory. You can allow a single run, set a rule for future requests or decline.

![Work map and approval request](../../assets/work/en/approval.webp)

[Watch the 7-second clip](../../assets/work/en/approval.mp4) · [Read the command](../../assets/work/en/approval.png)

Commands run with your user permissions, outside an OS sandbox. [Privacy and security](privacy-and-security.md)

## 4. How the result was checked

The recording stopped before approval. We tested the changed files separately in Chromium. At a 390-pixel viewport, the page width fell from 516 to 390 pixels. All three bars appeared. The page also fit at 360 and 1024 pixels.

| Before | After |
| --- | --- |
| ![Missing chart and clipped card](../../assets/work/en/before.png) | ![Restored chart and responsive cards](../../assets/work/en/after.png) |

[Work modes and checkpoints](desktop-and-agents.md) · [Android approvals](android-companion.md)
