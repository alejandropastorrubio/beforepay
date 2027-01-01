<p align="center">
  <img src="public/icons/icon.svg" width="72" alt="BeforePay logo" />
</p>
<h1 align="center">BeforePay</h1>
<p align="center"><strong>Where would this link take your money?</strong></p>

```text
https://paypal.com@payments.example/pay
```

Not to PayPal. A browser ignores everything before the `@`, so this link opens `payments.example`. The brand name and the word "pay" are both there, and neither says who gets paid.

BeforePay takes a payment link, a QR code or a screenshot and shows where it really goes, what looks wrong, and what nobody can confirm.

[![The report for that link: the decoy paypal.com@ in red, the real destination payments.example in green, the result "Warning signs detected" and the advice "Don't pay on this page"](docs/assets/beforepay-at-trick.png)](https://alejandropastorrubio.github.io/beforepay/?demo=paypal)

<p align="center">
  <a href="https://alejandropastorrubio.github.io/beforepay/"><b>Open the app</b></a> ·
  <a href="#three-links-to-try">Try three links</a> ·
  <a href="docs/methodology.md">How it decides</a>
</p>

It reached the **Top 5** at the Fintech Hackathon in London, in October 2026, and pitched in the final round.

[![Build and Pages deployment](https://github.com/alejandropastorrubio/beforepay/actions/workflows/pages.yml/badge.svg)](https://github.com/alejandropastorrubio/beforepay/actions/workflows/pages.yml)

## Three links to try

Guess first, then open the report. The address rules run for real, and nothing opens a payment page.

| Link | Who gets the money? | Report |
| --- | --- | --- |
| `www.paypal.com/checkoutnow` | It is PayPal's real address. Which shop is behind it, nobody can tell from the link. | [Open](https://alejandropastorrubio.github.io/beforepay/?demo=paypal-official) |
| `paypal.com@payments.example/pay` | Whoever owns `payments.example`. | [Open](https://alejandropastorrubio.github.io/beforepay/?demo=paypal) |
| `paypal.me/sofaseller/340` | A person. The name in the link is one they chose. | [Open](https://alejandropastorrubio.github.io/beforepay/?demo=paypal-personal) |

You can also [save this QR image](public/demo-qr-warning.png) and load it with **Upload screenshot**. It holds the `@` trick.

## It never says "safe"

Most of the design is about not promising too much:

- **Three results, and none of them is a guarantee:** *No known threats detected*, *Identity not verified* and *Warning signs detected*. There is no score.
- **Four roles that people mix up are kept apart:** who runs the website, who sells, who processes the payment and who ends up with the money. Without evidence from the bank's side, the last one always reads *Not verified*.
- **A check that did not run says so.** If a registry is down, the report says it has no answer instead of staying quiet.

The result comes from fixed rules and every warning shows its reason. No AI model decides anything. [The 12 criteria and what each one cannot prove](docs/methodology.md).

## What leaves your device

QR codes, screenshots and the address rules are handled in the browser. Two public lookups go out: a registry gets the domain, to find out how old it is, and Cloudflare's DNS gets the hostname. Neither gets the rest of the link. The screenshot reader downloads its text-recognition files the first time you use it. The app has no accounts, keeps no history and never opens the payment page. [Every detail](docs/details.md#privacy-and-limits).

## Run it

You need [Node.js](https://nodejs.org) 24.

```bash
git clone https://github.com/alejandropastorrubio/beforepay.git && cd beforepay
npm ci
npm run dev
```

`npm test` runs 170 tests, including a set of 114 addresses: known brands, disguises, ordinary names and personal payments. They check that the rules do what they say. They do not measure how much real fraud the app would catch, and nobody has measured that yet.

## Where to look in the code

| If you are curious about | Start here |
| --- | --- |
| How an address is taken apart | [`src/engine/analyze.ts`](src/engine/analyze.ts) |
| The 35 brands and the payment providers it knows | [`src/engine/reference.ts`](src/engine/reference.ts) |
| The 114 test addresses | [`tests/audit-corpus.ts`](tests/audit-corpus.ts) |
| The optional server checks, off in the public app | [`api/`](api), [setup guide](docs/API_SETUP.md) |

Built with React 19 and TypeScript. [What works today and how it is published](docs/details.md).

## Team

Alejandro Pastor Rubio, [Alejandro Treny](https://github.com/aleetreny), Ignacio Ortiz Serratosa and Alonso Quezada, 13 October 2026. This edition includes later updates from [aleetreny/beforepay](https://github.com/aleetreny/beforepay), with the original authors kept in the Git history. The report and the pitch from that day are in [docs/archive](docs/archive/README.md).
