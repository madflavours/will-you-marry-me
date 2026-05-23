# Will You Marry Me?

A static proposal-question experience for Kashyapi.

The app is one self-contained `index.html` file with inline CSS and JavaScript. It has no runtime dependencies, no build step, and no package manager requirement.

## Run Locally

Open `index.html` directly in any modern browser.

## Deploy On Vercel

This folder is ready to host as a static Vercel project.

1. Push this folder to a Git repository or upload it through the Vercel dashboard.
2. In Vercel, choose `Other` as the framework preset.
3. Leave the build command empty.
4. Leave the output directory as `.`.
5. Deploy.

`vercel.json` is included only to keep the static hosting behavior explicit. The app itself does not need Node, Python, or any install step.

## Flow

There are eight main questions. Each question has one correct answer and one wrong answer. A wrong answer opens a short witty correction page with only the correct answer available, then the flow continues.

The final question is:

```text
Will you marry me?
```
