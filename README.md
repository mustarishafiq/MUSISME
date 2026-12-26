<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Mustari Shafiq" width="100%">
</picture>
</p>

**I build business systems, connect them to AI, and run the infrastructure under them.**

Senior IT Executive in Malaysia. I lead and manage more than 20 deployed systems serving about 180 staff.

[mustari.my](https://mustari.my) · [LinkedIn](https://www.linkedin.com/in/mustarishafiq)

## [MCP Gateway](https://github.com/mustarishafiq/mcp-gateway)

**Turn any HTTP API into tools an AI app can use.** Import an API, choose which endpoints the AI may call, and connect Claude, ChatGPT or Cursor. The original system does not change.

<a href="https://github.com/mustarishafiq/mcp-gateway"><img src="assets/mcp-gateway.gif" alt="MCP Gateway live map: business systems on the left, the gateway in the middle, AI apps on the right" width="100%"></a>

- Client login with OAuth 2.1 and PKCE, and stored credentials encrypted with AES-256-GCM
- A write tool runs only if an admin turns it on and the user allows it when connecting

TypeScript, Node.js, Express, PostgreSQL, Docker

## [PadanBank](https://github.com/mustarishafiq/padanbank)

**Find out who paid which invoice.** It matches bank payments to unpaid invoices, explains every match, and learns from each confirmation.

<a href="https://github.com/mustarishafiq/padanbank"><img src="assets/padanbank.png" alt="PadanBank dashboard: money received, split into confirmed, certain, in approval, to review and no match" width="100%"></a>

- All 1,402 payments it marked as certain were correct, in a [benchmark of 3,866 synthetic payments](https://github.com/mustarishafiq/padanbank#accuracy)
- PostgreSQL row-level security keeps each company's data apart

Laravel, React, TypeScript, PostgreSQL, Docker

## [Keepslip](https://github.com/mustarishafiq/keepslip)

**Snap a receipt, find it later, get reminded before the warranty ends.** Send a photo to your own Telegram bot. It reads the receipt and asks you to check before saving.

<a href="https://github.com/mustarishafiq/keepslip"><img src="assets/keepslip.jpg" alt="Keepslip on a computer and a phone, showing warranties that end soon" width="100%"></a>

- Date, currency and total were right or flagged on [all 24 invented test receipts from 21 countries](https://github.com/mustarishafiq/keepslip/blob/main/docs/reading-test.md)
- The demo runs offline with one Docker command

Laravel, React, Telegram, Docker

## Also

- [**DevOps final project**](https://github.com/mustarishafiq/devops-bootcamp-project): AWS infrastructure as code, deployed without opening SSH, with monitoring. Terraform, Ansible, GitHub Actions, Prometheus, Grafana.
- [**mustari.my**](https://github.com/mustarishafiq/mustari.my): my website, with a 3D bridge. Next.js, TypeScript, Three.js.

*The names and figures in these screenshots are sample data.*
