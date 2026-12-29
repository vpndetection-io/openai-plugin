# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin) VPNDetection Plugin for ChatGPT and Codex

[![version](https://img.shields.io/github/package-json/v/vpndetection-io/openai-plugin?filename=plugin.json)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/openai-plugin)](LICENSE)

The official [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin) plugin for [ChatGPT](https://chatgpt.com) and [Codex](https://developers.openai.com/codex).

Ask what a visitor's IP address hides behind: a VPN, Tor, a proxy, a privacy relay, a server, or nothing. Give it one address, or a whole export of sign-ups or log lines, and it keeps each answer next to the line it came from. It also knows our databases: what's in each one, how big it is, and which ones your organization holds.

## Getting Started

VPNDetection is in the plugin directory ChatGPT and Codex share: [add it from its listing](https://chatgpt.com/plugins/plugin_asdk_app_6accd4f290588191a74086b26d749253) and sign in when it asks. Codex also installs it from the command line:

```console
codex plugin marketplace add vpndetection-io/openai-plugin
codex plugin add vpndetection@vpndetection
codex mcp login vpndetection
```

The last line signs you in with your VPNDetection account, where you pick the API key Codex should use. Codex never sees the key: our MCP server uses it on your behalf, and requests count against that key's plan like any other API call. The database tools need a key with the `db.download` scope, which your organization's `Default` key has.

One install covers the Codex CLI and Codex in the ChatGPT desktop app. The IDE extension takes no plugins, so give your editor the server alone, with `codex mcp add vpndetection --url https://mcp.vpndetection.io/mcp`.

You need a VPNDetection account for this, but no paid plan: on the free plan, a lookup tells you whether the address is a VPN, a Tor node or a privacy relay, whether it is anycast, its reverse DNS name, its country and the network that announces it, on your organization's quota. Past the quota, lookups are refused until it resets, and a paid plan adds the proxy, hosting, bot and other detections.

To disconnect Codex, run `codex mcp logout vpndetection`, or remove it under Connected applications at [app.vpndetection.io/settings/account/sessions](https://app.vpndetection.io/settings/account/sessions?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin). Access ends within about a minute.

## What's in it

- The VPNDetection MCP server at `https://mcp.vpndetection.io/mcp`, with nine tools that only read: `lookup_ip`, `lookup_ips`, `check_file`, `lookup_provider`, `my_entitlement`, `list_databases`, `database_metadata`, `database_checksum` and `list_downloads`. ChatGPT opens a list it has checked beside the chat, to filter and to save as a CSV. A tenth tool, `list_rows`, fetches the rest of that list.
- Four skills that say how to use them well:
  - `check-ips` checks one address or a list, and reads the result's `coverage` so a field your plan doesn't include is never reported as a "no".
  - `review-traffic` screens a signup, login or order export and keeps each verdict next to the record it came from.
  - `database-files` answers which databases you hold, how big they are, whether your copy is intact and why a download failed.
  - `analyze-database` explains a database's columns and sample rows, and in Codex analyzes a downloaded copy.

## Try it

- "Is 45.83.91.1 a VPN?"
- "Here's yesterday's signup export. Which accounts came from proxies or Tor?"
- "Which databases are we licensed for, and how big is the latest VPN build?"

## What it sends

The plugin runs nothing on your machine. ChatGPT or Codex sends the IP addresses, VPN names and database IDs you ask about, and the user agent beside an address in what you share, to `https://mcp.vpndetection.io/mcp`, which calls the VPNDetection API with the key you picked and returns the answer.

If you have it check a file, the whole file goes there, its other columns too, and ChatGPT asks you first. We delete the file as soon as it's read. We keep the checked copy for up to two days, and a list of addresses you check in ChatGPT as well, so that it can open the list beside the chat and you can save it.

Each request is logged against that key as any API call is. Our privacy policy is at [vpndetection.io/privacy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin), and questions go to support@vpndetection.io.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
