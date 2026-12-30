# Experimentation Agent plugin

This repository contains the
Claude Code / Codex plugin: eight skills that guide an experiment from idea to decision, and the connection to the
hosted sandbox, where every plan, approval, report and decision is recorded and governed.

> **Synthetic data only.** Do not upload real customer, user or business data.

## Before you start

Install the plugin in Claude Code or Codex, then sign in with a verified Google account. Your personal workspace opens automatically. Use synthetic test data only.

## Claude Code

```text
/plugin marketplace add sophiachen2019/experimentation-mcp-plugin
/plugin install experimentation@s-curve
/reload-plugins
```

Open `/mcp`, select **experimentation**, choose **Authenticate** and sign in with your Google account.

## Codex

```sh
codex plugin marketplace add https://github.com/sophiachen2019/experimentation-mcp-plugin.git
codex plugin add experimentation@s-curve
```

Merge the [server settings](plugins/experimentation/clients/private-pilot/codex.toml) into `~/.codex/config.toml` once. Keep existing entries for other agents. Run `codex mcp login experimentation`, complete Google sign-in and open a new chat.

## First check

Ask “Which experimentation workspace am I connected to? Show me the available demos.”

Start with a synthetic experiment or plan a test. Review the plan, data attachment and decision before confirming each step.

## Things to try

- "I want to test whether a shorter onboarding flow improves activation. Help me design it."
- "How many users and days do I need to detect a 2-point lift?"
- "What needs attention across my experiments?"
- "Is it safe to ship?" on a loaded demo that has matured.

Some steps always need you, not the agent: approving a plan, attaching data, recording a decision or a rollout. The
agent shows exactly what would be recorded and records it only after you say yes in your own words.

## See your experiments on the web

When you connect the plugin, clicking **Finish connecting and open my workspace** signs in both your coding agent and
**[the experiment portal](https://experimentation-mcp-pilot-154742125932.us-central1.run.app/experimentation-agent/demo/)**
at once—your browser stays signed in for 30 days. The portal shows the same workspace your agent uses: the experiment
repository, monitoring and health, reports, and the steps waiting on a person, and refreshes automatically when you
switch back from Claude Code or Codex. You can approve a plan, attach data or record a decision there instead of in
chat; either way the record carries your Google-verified email. Choose **Sign out** in the portal to end your browser
session.

## Good to know

- **Your workspace is yours.** Google confirms your email at sign-in, and each person's experiments are kept apart.
- **Sandbox retention & reset:** Sandboxes hold up to 50 experiments, and idle sandboxes expire after 30 days. Ask “Reset my sandbox workspace” anytime to clear your workspace and start fresh (confirmed in two steps).
- **Updates:** run `/plugin marketplace update s-curve` to get new skill versions.
- **Something wrong?**

  | What you see | Fix |
  | --- | --- |
  | Google sign-in fails | Check that your Google email is verified, then reconnect the plugin |
  | `/mcp` shows experimentation as failed or needing authentication | Choose it, then **Authenticate** again |
  | The portal asks to sign in again | Open the portal link above and choose **Sign in with Google** |
  | `/plugin marketplace add` fails | Check the marketplace URL and your connection to GitHub |

## Send feedback

Ask “Preview feedback for the Experimentation Agent team.” Review the category, sender and message, then confirm, edit or cancel.
