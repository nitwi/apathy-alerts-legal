# Agent Instructions

This repository hosts the public Terms of Service and Privacy Policy pages for the Discord bot **Apathy Alerts**.

Keep these pages aligned with the actual bot implementation in the sibling/local project:

```text
C:\Users\HaoDC\Desktop\Discord Bots\Apathy Alerts
```

Primary bot source file:

```text
C:\Users\HaoDC\Desktop\Discord Bots\Apathy Alerts\apathy_alerts.py
```

## Core Rule

When Apathy Alerts gains, removes, or materially changes a feature that affects server administrators, Discord users, stored data, permissions, role assignment, reminders, customization, or private monitoring, update `terms.html` and/or `privacy.html` in this repository before publishing.

## Automatic Maintenance Requirement

Treat this repository as a required companion repository for the Apathy Alerts bot. Any agent that updates bot behavior in the main bot project must automatically evaluate whether this legal site also needs an update. Do not wait for a separate user request if the bot change clearly affects the Terms or Privacy Policy.

If a bot change affects any item in the feature inventory or data inventory below, perform these steps:

1. Update `terms.html` and/or `privacy.html` in this repository.
2. Keep wording consistent with the actual implementation in `apathy_alerts.py`.
3. Preserve the public GitHub Pages URLs unless the repository or Pages settings change.
4. Commit and push the legal updates after verification, unless the user explicitly asks not to push.
5. Mention the legal update in the bot-change summary so the user knows the policies stayed aligned.

If no policy update is needed, say that explicitly in the final summary for the bot change.

This repository is not just documentation. It is part of the bot verification workflow and should be maintained whenever the bot's data use, command behavior, role assignment behavior, or administrator-facing features change.

## Files

- `index.html`: landing page linking to policy pages.
- `terms.html`: public Terms of Service.
- `privacy.html`: public Privacy Policy.
- `styles.css`: static styling.
- `README.md`: repo/site notes.

This is a static GitHub Pages site. Do not add a backend or collect analytics unless the privacy policy is updated first.

## Current Bot Feature Inventory

The policies should reflect that Apathy Alerts may provide:

- Public Fisch schedule and reminder notifications.
- Season reminders.
- Daily Shop reminders.
- Shady Alchemist reminders.
- Black Market reminders.
- Rare Goods Dealer reminders.
- Bait Merchant reminders.
- Apex hunt reminders, including Mosslurker, Narwhal, and Dreadfin.
- Crew daily/weekly reminder pings.
- Admin Abuse and update/relic reminder pings.
- Per-server notification channel and ping-role configuration.
- Per-server reminder timing customization.
- Per-server custom notification embed text/templates.
- Setup diagnostics and interactive setup panels.
- Role mapping panels for administrators.
- User-facing role assignment panels/dropdowns for self-assignable ping roles.
- Private owner-only macro activity monitoring for the bot operator, configured by environment variables and not by public guild administrators.

## Data Inventory To Keep Reflected In Privacy Policy

The bot may store or process:

- Discord guild/server IDs.
- Discord channel IDs configured for notifications.
- Discord role IDs configured for pings or self-assignment.
- Discord message IDs and channel IDs for persistent role assignment panels.
- Role assignment mappings for self-assignable notification roles.
- Custom notification message templates configured by administrators.
- Reminder timing preferences configured by administrators.
- Interaction data needed to process slash commands and component interactions.
- Discord user/member IDs temporarily when users interact with role assignment dropdowns.
- Permission and role hierarchy information temporarily when checking whether the bot can assign roles.
- Private owner-only macro monitoring state, including webhook activity timestamps and message links for private alerting.

The bot should not be described as storing general chat message contents, direct messages, passwords, payment data, or selling user data unless the implementation changes.

## Update Checklist

Before committing policy updates, compare the legal pages against the current bot implementation and answer:

- Did a new command group get added?
- Did a new reminder/notification category get added?
- Did the bot start storing a new kind of ID, message, template, or setting?
- Did role assignment behavior change?
- Did setup panels/components change materially?
- Did private owner-only monitoring change?
- Did the bot add external services, analytics, hosting, logging, or third-party data sharing?
- Did command visibility, permissions, or administrator controls change?
- Did command registration or sync workflow change in a way administrators should understand?
- Did persistent setup panels, role assignment panels, or automatic panel refresh behavior change?
- Did notification/reminder customization, custom templates, or embed validation behavior change?
- Did any automatic operational feature change, such as hidden launch scripts, command sync scripts, or persistent panel refreshes?

If yes to any item, update `terms.html` and/or `privacy.html`.

## Bot Companion Automation Inventory

The bot project currently includes operational scripts and automatic behaviors that future agents should account for when documenting or changing the bot:

- `register_commands.py`: syncs slash commands to configured guilds or globally without running the bot gateway.
- `start_bot_hidden.vbs`: starts the bot hidden on the local Windows machine.
- `aa_config.sqlite`: active local SQLite configuration database.
- `aa_config.json`: legacy JSON config source that may be imported into SQLite.
- Persistent role assignment panels are stored in SQLite and refreshed when mappings change or when the bot starts.
- The bot does not run a scheduled watchdog by default. If a watchdog or auto-restart service is reintroduced, update the policies if it changes logging, uptime guarantees, or data handling.

If any of these are removed, renamed, or materially changed, update this `AGENTS.md` and consider whether `terms.html`, `privacy.html`, or `README.md` need changes.

## Cross-Repository Workflow

When working from the main bot repository, the legal repository is expected at:

```text
C:\Users\HaoDC\Desktop\Discord Bots\apathy-alerts-legal
```

If it is not present, clone it from:

```text
https://github.com/nitwi/apathy-alerts-legal
```

Before pushing policy changes:

```text
git status --short
git diff
git log --oneline -5
```

After editing and verifying:

```text
git add AGENTS.md terms.html privacy.html README.md index.html styles.css
git commit -m "Update legal policies for bot changes"
git push
```

Only stage files that were intentionally changed.

## Writing Guidelines

- Keep the tone clear, direct, and readable.
- Do not overpromise uptime, security, or legal compliance.
- Keep reminders described as best-effort.
- Say server administrators are responsible for configured channels, roles, and custom messages.
- Say role assignment only works where Discord permissions and role hierarchy allow it.
- Say users can contact the bot operator through the server where the bot is installed or the listed support/contact method.
- Avoid mentioning secrets, tokens, private channel IDs, or exact local file paths in public pages.

## GitHub Pages

This repository is intended to be published with GitHub Pages.

Expected public URLs:

```text
https://nitwi.github.io/apathy-alerts-legal/terms.html
https://nitwi.github.io/apathy-alerts-legal/privacy.html
```

If repository name or Pages settings change, update this section and the README.

## Verification Before Push

- Open `index.html`, `terms.html`, and `privacy.html` locally or through a static preview.
- Confirm links work.
- Confirm the Terms and Privacy pages still mention Apathy Alerts by name.
- Confirm no private tokens, IDs, or secrets were added.
- If bot behavior changed, confirm the relevant policy sections were updated.

## Commit Guidance

Use concise commit messages, for example:

```text
Update policies for role assignment panels
```

Do not force push unless explicitly instructed.
