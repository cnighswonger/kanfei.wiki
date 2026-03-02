# Claude API Key Setup

This guide explains how to create an Anthropic API key and connect it to Kanfei Nowcast.

Audience: users with a working weather station setup and basic web/UI familiarity.

## Before You Start

You need:

- a working Kanfei install
- access to Kanfei Settings in your browser
- an Anthropic account with API access
- internet access from the Kanfei host

## Step 1: Create (or Sign In to) Your Anthropic Account

1. Open the Anthropic Console in your web browser.
2. Sign in, or create an account if you do not have one.
3. Complete any required verification/billing setup.

Tip: If billing or usage limits are required, complete those first to avoid setup confusion later.

## Step 2: Generate an API Key

1. In the Anthropic Console, open API key management.
2. Click to create a new API key.
3. Give it a clear name (example: `kanfei-nowcast-home-station`).
4. Create the key.

Important:

- Copy the key immediately.
- Treat it like a password.
- Do not post it in screenshots, chat, or public repos.

## Step 3: Save the Key Securely

Before you paste into Kanfei, store a backup in a password manager.

If you lose the key later, you usually cannot view it again and must create a new one.

## Step 4: Enter the Key in Kanfei

1. Open Kanfei in your browser.
2. Go to **Settings**.
3. Open the **Nowcast** section/tab.
4. Find the field for the Claude/Anthropic API key.
5. Paste your API key.
6. Enable **AI Nowcast**.
7. Save settings.

If a disclaimer prompt appears, read it thoughtfully and accept it to continue.

## Step 5: Verify It Works

1. Open the **Nowcast** page.
2. Trigger a generation (or wait for scheduled run).
3. Confirm you receive a nowcast result.

You can also check:

- **Settings -> Usage** for usage/cost activity
- API endpoints such as `/api/nowcast` and `/api/usage/status` if needed

## Recommended Safe Defaults

For first-time setup, use conservative settings:

- moderate run interval (avoid very frequent cycles initially)
- default model setting
- monthly budget enabled
- auto-pause enabled when budget is reached

This prevents unexpected cost spikes while you tune behavior.

## Common Problems and Fixes

## “Nowcast won’t generate”

Check:

- API key is pasted correctly (no extra spaces)
- nowcast is enabled
- host has internet connectivity
- budget is not paused

## “Invalid API key” or auth errors

- Regenerate a fresh key in Anthropic Console
- Replace old key in Kanfei Settings
- Save settings again

## “It worked once, then stopped”

Check:

- budget/usage pause status
- network/DNS issues on host
- service logs for API errors

## Security Best Practices

- Never share API keys in screenshots or support posts.
- Rotate key immediately if exposed.
- Use one key per environment when possible.
- Keep host and browser secure (updates, strong passwords, limited access).

## Quick Checklist

- [ ] Anthropic account ready
- [ ] API key created and safely stored
- [ ] Key pasted into Kanfei Settings
- [ ] Nowcast enabled and saved
- [ ] Test nowcast generated successfully
- [ ] Budget limits configured

## Related Pages

- [Nowcast System](Nowcast-System)
- [Feature Flags and Settings Tabs](Feature-Flags-and-Settings-Tabs)
- [Troubleshooting](Troubleshooting)
- [Security and Networking](Security-and-Networking)
