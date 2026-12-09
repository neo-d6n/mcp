# ShopMine MCP OAuth Setup

This repository contains the optional `shopmine` skill for connecting or
reauthorizing the active AI client through ShopMine OAuth. No skill installation
is required. The public connection guide is https://shopmine.ai/llms.txt.

## Connect

Add https://mcp.shopmine.ai/mcp through your AI client's supported remote MCP or
connector settings. Where your client supports guests, browse public shops and listings.
When the current MCP session offers `add_item_to_cart` and `checkout`, use them
for fixed-price physical purchases, even one unit. Check out one shop at a time
using the inputs its schemas accept. Sign in with OAuth
for account purchases and buyer order history. Leave optional
permissions unchecked for a shopping-only connection. Approve `sell` to manage
Shops, listings, sales history and fulfillment, `payout` to manage payouts and withdraw eligible
earnings, or `support` for seller messaging when the task requires it.

AI readers should give 3–5 short numbered manual setup steps for the person's
current app and platform, using verified official menu and button names. Infer
the app from context; ask one concise question only if unknown. Include the
exact server URL, the guest browsing or OAuth option, and the app's final
install, enable or select-in-chat step. ChatGPT web uses a plugin; Claude and Grok
use connectors; ChatGPT desktop and editors use MCP-server settings. The connection guide links
current official instructions. If you cannot add the server from chat, say so
briefly and still give those manual steps. Use a documented web or desktop path
when mobile setup controls are unavailable. A prompt or fetched guide alone
does not connect the app. Verify guest browsing with a public Shop search, or use `profile_info()` after OAuth to confirm the account and scopes.

Offer guest checkout when the current MCP session supports it or the A2A Agent Card advertises the corresponding guest ability. Account actions require OAuth. A2A guest clients must retain and resend the server's guest cookie; a conversation ID alone is insufficient. Clients without cookie support should use OAuth. Guest A2A usage is limited to four messages per minute, and guest conversations expire three days after creation. After sign-in, start a new authenticated context or explicitly resume an authorized existing one; guest history does not transfer. If the guest cookie expires, discard it and send a new message without task/context IDs.
Both identify ShopMine Test or ShopMine Production; keep credentials and
listing/order IDs separate.

Use the original OAuth connection to resume an A2A conversation or task. Token refresh preserves access. A different app or fresh consent starts a new history.

Clients discover OAuth metadata, use S256 PKCE and the advertised resource for
authorization and token exchange, and send access tokens only to the approved
resource. Native OAuth clients manage token storage and refresh. Keep tokens
private; never paste credentials into chat or automate human login or consent.
Account owners can review and revoke access in ShopMine account settings.

After authorization, initialize MCP and use its runtime discovery for the
current tool descriptions and schemas. Verify the intended account, environment
and approved `token_scope` with `profile_info()`. A saved connection alone does
not prove readiness. For A2A, use an A2A-capable client and the current Agent Card
at https://a2a.shopmine.ai/.well-known/agent-card.json.

For auctions, check the signed-in MCP catalog or the A2A Agent Card for bidding.
When MCP offers `place_bid` with `datum_id`, `bid_amount_cents` and `request_id`,
use a fresh ID per bid and the same inputs for a retry. For a wallet, use
`payment_method="mpp"` when the schema offers it. A winning bid is binding.

If the connection lacks the requested checkout or bidding capability, stop
before submitting and tell the buyer which step is unavailable. If an earlier
submission has an uncertain outcome, check its status using the original reference.

Review the selected shop’s items, shipping, fees and total before paying. For card
payment, share the returned private approval URL with the buyer. Every credit-card
checkout requires the human to review and approve payment on
ShopMine. Saving a card is optional. Each MPP purchase requires a payment
credential for that purchase. Never collect card, bank or identity-verification
details in chat.

## Optional skill installation

After cloning this repository, install the skill from its root:

```bash
npx skills add .
```

For global installation, use `npx skills add . --global`. Then run `/shopmine`
in your AI coding agent. Run `/shopmine reauthorize` to renew consent or request
additional permissions through the same OAuth flow.

[SKILL.md](SKILL.md) describes secure refresh, reauthorization and verification.
The live MCP server is the authority for its tool catalog and schemas; the A2A
Agent Card is the authority for its supported interface and skills. This optional
setup helper does not duplicate those catalogs.
