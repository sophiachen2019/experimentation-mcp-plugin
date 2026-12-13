# Experimentation Agent — private pilot

Thanks for joining the private pilot of the AI-Native Experiment Management Platform. This repository holds the
Claude Code / Codex plugin: eight skills that guide an experiment from idea to decision, and the connection to the
hosted pilot service, where every plan, approval, report and decision is recorded and governed.

> **Synthetic data only.** The pilot is a sandbox. Do not upload real customer, user or business data.

## Before you start

Anyone can install this public plugin. [Request private MCP access](https://www.scurvedata.com/experimentation-agent/#pilot) with the Google account you’ll use to sign in. Wait for approval before connecting. Use synthetic test data only.

## Claude Code

```text
/plugin marketplace add sophiachen2019/experimentation-mcp-plugin
/plugin install experimentation@s-curve
/reload-plugins
```

Open `/mcp`, select **experimentation**, choose **Authenticate** and sign in with your invited Google account.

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

Open **[the experiment portal](https://experimentation-mcp-pilot-154742125932.us-central1.run.app/experimentation-agent/demo/)**
and choose **Sign in with Google**, with the same Google account. It shows the same workspace your agent uses: the
experiment repository, monitoring and health, reports, and the steps waiting on a person. You can approve a plan,
attach data or record a decision there instead of in the chat; either way the record carries your Google-verified
email. The page keeps you signed in while the tab is open; **Sign out** forgets it.

## Good to know

- **Your workspace is yours.** Google confirms your email at sign-in, and each person's experiments are kept apart.
- **Updates:** run `/plugin marketplace update s-curve` to get new skill versions.
- **Something wrong?**

  | What you see | Fix |
  | --- | --- |
  | Browser says "This account is not in the private pilot" | Sign in with the Google account you gave us, or reply to your invitation email |
  | `/mcp` shows experimentation as failed or needing authentication | Choose it, then **Authenticate** again |
  | The portal says the sign-in "did not start in this tab" | Open the portal from the link above (not another address for the service) and sign in again |
  | `/plugin marketplace add` fails | Check the marketplace URL and your connection to GitHub |

Questions and feedback: reply to your invitation email. We read every one.
