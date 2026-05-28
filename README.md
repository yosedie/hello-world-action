# Yosedie Greeting Action

A custom **GitHub Action** that prints a beautiful greeting, personal signature, and system logging information inside your GitHub Action runners.

## How to Use it in Your Workflows

You can easily integrate this action into any GitHub workflow by adding the following step to your `.github/workflows/main.yml` file:

```yaml
name: Run Custom Action

on: [push]

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run Yosedie's Greeting Action
        uses: yosedie/hello-world-action@main
        with:
          who-to-greet: "Your Name"
```

## Branding & Logs

When this action runs, it will print a terminal card inside the runner logs:

```text
================================================================
🚀 CUSTOM ACTION TRIGGERED SUCCESSFULLY!
================================================================
  👋 Hello, Your Name!
  ⚡ This custom action is running live on a GitHub Runner.
  🧠 Built with passion by @yosedie.
  🌐 Check out my portfolio: https://yosedie.github.io
================================================================
```

---
*Created and maintained by [yosedie](https://yosedie.github.io).*
