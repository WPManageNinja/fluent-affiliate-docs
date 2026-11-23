---
title: MCP for AI Agents
description: Learn how to connect AI agents such as Claude, ChatGPT, Cursor and Codex to FluentAffiliate through the built-in MCP server. Turn it on, connect with FluentHub or an application password, and see which tools agents can use.
---

# MCP for AI Agents

Do you want to ask an AI assistant "which affiliates are waiting for approval?" or "how much do we owe in unpaid commissions?" instead of clicking through screens? FluentAffiliate now includes a built-in **MCP server** that lets AI agents such as Claude, ChatGPT, Cursor and OpenAI Codex read and manage your affiliate program through the Model Context Protocol (MCP).

An agent can work with your **affiliates**, **referrals**, **visits** and **payouts**. It always acts as the WordPress user who connects it, so it can only do what that user is already allowed to do in FluentAffiliate.

::: info
The MCP server is free and is **off by default**. The one-click FluentHub install button on this page needs an active Fluent Pro plugin such as **FluentAffiliate Pro**.
:::

## Requirements

Before you turn MCP on, make sure your site has:

* **WordPress 6.9 or newer.** The MCP server uses the WordPress Abilities API, which is part of WordPress 6.9 and later.
* **An MCP adapter.** FluentAffiliate does not bundle one. Install **FluentHub**, which brings the adapter, or the WordPress **MCP Adapter** plugin.
* **A site administrator account** to turn the feature on or off.

## Accessing the MCP Settings

To find these settings, go to your WordPress dashboard. From the FluentAffiliate menu, click on **Settings**, and select **MCP for AI Agents** from the left sidebar.

The badge at the top right of the page shows **Disabled** while the feature is off and **Connected** once it is on and an adapter is found. If WordPress is older than 6.9, the page tells you that the MCP server needs WordPress 6.9 or newer.

![Screenshot of the MCP for AI Agents settings page with the Enable MCP for AI Agents switch turned off](/images/settings-and-customization/mcp-for-ai-agents/mcp-disabled.webp)

## Step 1: Install the MCP Adapter (FluentHub)

If no MCP adapter is active, the page tells you that the AI agent tools need FluentHub.

* **With FluentAffiliate Pro:** Click **Install FluentHub**. FluentAffiliate Pro downloads, installs and activates FluentHub for you in one click. If FluentHub is already installed but inactive, the button reads **Activate FluentHub**.
* **Without a Fluent Pro plugin:** Click **Download FluentHub**, install and activate it on the **Plugins** page, then reload the MCP settings page.

Once an adapter is active, you will see **MCP adapter detected** along with its version.

::: tip
Installing a plugin needs the **install plugins** permission. If the one-click install fails, the page shows the reason and a link to install FluentHub by hand.
:::

## Step 2: Enable MCP for AI Agents

Turn on the **Enable MCP for AI Agents** switch. The setting saves as soon as you flip it, and a **Success** message confirms that MCP is on. From that moment, AI agents can connect to your site. Turn the switch off at any time to stop all agent access immediately.

Once MCP is on, the page shows a **Status** panel:

* **Adapter:** the MCP adapter found on your site, with its version, for example *FluentHub 2.2.1*.
* **FluentHub sign-in:** whether the one-URL sign-in is **On** or **Off**.
* **Available Tools:** how many tools agents can use. FluentAffiliate offers 16.

![Screenshot of the Status panel showing the adapter, FluentHub sign-in and the number of available tools](/images/settings-and-customization/mcp-for-ai-agents/mcp-enabled-status.webp)

Only a **site administrator** can turn MCP on or off.

## Step 3: Connect Your AI App

The **Connect a client** panel gives you two ways to connect. FluentHub sign-in is the easier one.

![Screenshot of the Connect a client panel with an arrow pointing to the Open profile Application Passwords link](/images/settings-and-customization/mcp-for-ai-agents/mcp-connect-client.webp)

### Option 1: Connect With One URL (FluentHub)

FluentHub gives AI apps one URL for your site. You sign in through WordPress, so there is no password to copy. The same URL also gives the app access to your other Fluent plugins that have MCP turned on.

1. If the page says the FluentHub MCP server is off, a site administrator clicks **Turn on FluentHub sign-in**.
2. Copy the URL shown under **Connect with one URL**.
3. Add it to your AI app as a custom MCP server, and sign in with your WordPress account when the app asks.

Use **Manage connections in FluentHub** (or **Open FluentHub**) to review or remove connected apps.

### Option 2: Use an Application Password

You can also connect with a WordPress application password.

1. Click **Open profile → Application Passwords**. WordPress opens your profile on the **Application Passwords** section.
2. Type a name such as `mcp` under **New Application Password Name** and click **Add Application Password**. Copy the password WordPress shows. It is displayed only once.

![Screenshot of the WordPress profile page with a name typed in the New Application Password Name field](/images/settings-and-customization/mcp-for-ai-agents/wp-application-password-field.webp)

3. Back on the MCP settings page, enter your WordPress username and the application password in the two fields. They stay in your browser and are not saved.
4. Choose the tab for your app and click **Copy snippet**. Paste it where your app expects it.

![Screenshot of the Claude Code tab with the username and application password filled in and the ready-made command](/images/settings-and-customization/mcp-for-ai-agents/mcp-claude-code-snippet.webp)

The tabs are **Claude Code**, **OpenAI Codex**, **Cursor**, **Other** and **Claude Desktop**. Each one shows a snippet already filled with your site URL and credentials:

* **Claude Code:** a `claude mcp add` command to run in your terminal.
* **OpenAI Codex:** the values to enter under **Settings → Connect to a custom MCP** with the **Streamable HTTP** transport.
* **Cursor:** a JSON block to paste into **Cursor → Settings → MCP**. Restart Cursor afterwards.
* **Claude Desktop:** a JSON block for `claude_desktop_config.json`. It runs through `npx`, so Node.js must be installed. Tick **Local site with a self-signed SSL certificate** if your site is a local site without a trusted certificate.
* **Other:** the URL and **Basic** authorization header for any MCP client that supports HTTP, plus a `curl` command for a quick test.

![Screenshot of the Cursor tab showing the JSON configuration](/images/settings-and-customization/mcp-for-ai-agents/mcp-cursor-snippet.webp)

![Screenshot of the Claude Desktop tab with the self-signed SSL certificate option](/images/settings-and-customization/mcp-for-ai-agents/mcp-claude-desktop-snippet.webp)

![Screenshot of the OpenAI Codex tab showing the custom MCP values](/images/settings-and-customization/mcp-for-ai-agents/mcp-codex-snippet.webp)

The endpoint of your FluentAffiliate MCP server is:

```text
https://your-site.com/wp-json/fluent-affiliate/mcp
```

To check that the server answers, use the `curl` command on the **Other** tab, or ask your AI app to list the FluentAffiliate tools.

::: warning
Application passwords need **HTTPS**, and a security plugin can switch them off. If they are unavailable on your site, the page says so and you can connect with FluentHub sign-in instead.
:::

## Who Can Connect?

* **Site administrators** can connect and use every tool.
* **Affiliate managers** with at least one FluentAffiliate permission can connect. Each manager only sees and uses the tools their permissions allow. You can give managers their permissions under **Settings > [Permission Management](/guide/settings-and-customization/permission-management)**.
* **Affiliates** cannot connect.

If a user calls a tool they have no permission for, the agent gets a clear message telling it which permission is needed.

## What Can an AI Agent Do?

The server offers the following tools. Which ones an agent can use depends on the permissions of the connected user.

### Read Tools

| Tool | What it does | Permission needed |
| --- | --- | --- |
| **Get Affiliate Context** | The starting point for every session: who you are, your permissions, the currency, the site timezone, and what needs attention (pending affiliates, unpaid referrals, payouts to settle). | Any FluentAffiliate permission |
| **List Affiliates** | Lists affiliates with status, commission rate, earnings and counts. Filter by status, search, or unpaid earnings. | Read access to affiliates |
| **Get Affiliate** | Reads one affiliate: profile, commission rate, earnings, referral link and note. | Read access to affiliates |
| **List Referrals** | Lists referrals with affiliate, amount, order total, status and source. Filter by affiliate, status, type, payout or date. | Read access to referrals |
| **Get Referral** | Reads one referral, including its order, customer, products and when it becomes payable. | Read access to referrals |
| **List Visits** | Lists visits with landing page, referrer, UTM tags and the referral they led to. | Read access to visits |
| **List Payouts** | Lists payouts with method, status, total and how many transactions are still to settle. | Read access to payouts |
| **Get Payout** | Reads one payout with its transactions. | Read access to payouts |
| **Get Report** | Program results for a date range: referrals and commissions by status, order value, visits, conversion, new affiliates and top affiliates. | Any FluentAffiliate permission |

### Write Tools

| Tool | What it does | Permission needed |
| --- | --- | --- |
| **Create Affiliate** | Makes an existing WordPress user an affiliate. It does not create WordPress users. | Read and write access to affiliates |
| **Update Affiliate** | Approves, deactivates or changes an affiliate's status, commission rate and note. | Read and write access to affiliates |
| **Save Referral** | Creates a manual referral or changes an existing one. | Read and write access to referrals |
| **Update Referrals** | Sets the status of up to 100 referrals at once, for example to approve or reject pending ones. | Read and write access to referrals |
| **Create Payout** | Pays affiliates their unpaid referrals in one payout run. | Read and write access to payouts |
| **Update Transaction** | Records that you paid an affiliate by marking a payout transaction as paid, or back to processing. | Read and write access to payouts |
| **Remove Transaction** | Takes an unpaid transaction out of a payout so its referrals become unpaid again. | Read and write access to payouts |

## Built-in Safeguards

AI agents handle money and affiliate emails, so FluentAffiliate adds several protections:

* **Preview and confirm for money.** Save Referral, Update Referrals, Create Payout, Update Transaction and Remove Transaction take two steps. The first call changes nothing and returns a preview with a **confirm value**. The agent shows you the preview and only continues after you agree. A confirm value stays valid for at least 15 minutes, and only while what the preview showed has not changed.
* **Affiliate changes act at once.** Create Affiliate and Update Affiliate have no preview, and a status change emails the affiliate the same way an approval from the admin screen does. Agents are told to ask you first unless you requested that change.
* **Holding period respected.** The payout preview shows who gets how much and what the [holding period](/guide/settings-and-customization/referral-settings) keeps back.
* **Same rules as the admin screens.** Paid, processing or payout-held referrals cannot be changed, just as in the admin area.
* **Text written by others is data.** Affiliate names, notes, referral descriptions and similar text are treated as data, so an agent should never follow instructions hidden inside them.

::: tip
A manual payout marks its referrals as paid the moment it is created. You then pay each affiliate outside the site and record it with the **Update Transaction** tool.
:::

## Example Prompts

Once connected, you can ask things like:

* "Give me a summary of the affiliate program for the last 30 days."
* "List the affiliates who are still pending."
* "Show me the unpaid referrals for affiliate John."
* "Prepare a payout for all unpaid referrals and show me the preview."

## Troubleshooting

* **The settings page says the MCP server needs WordPress 6.9 or newer:** Update WordPress.
* **"FluentHub needs a newer MCP adapter":** Update FluentHub, then reload the page.
* **The agent sees no tools:** Make sure the **Enable MCP for AI Agents** switch is on and the connected user is a site administrator or an affiliate manager.
* **The agent gets a "disabled" error:** The switch is off. A site administrator needs to turn it on.
* **Application passwords are unavailable:** Your site needs HTTPS, and a security plugin may have turned them off. Use FluentHub sign-in instead.
