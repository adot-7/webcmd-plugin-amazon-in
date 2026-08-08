# webcmd-plugin-amazon-in

Standalone Webcmd commands for Amazon.in, including authenticated cart access.

## Rachel Integration

This repository is a drop-in replacement for the `amazon-in` plugin that ships
inside the main Webcmd repository. It keeps the existing site and command names,
so Rachel does not need a command-level integration change.

Use one Webcmd browser profile per Telegram user and Amazon account. The user
completes login in the Webcmd browser; Rachel stores only the profile mapping,
not credentials or cookies.

## Replace The Monorepo Plugin

If `amazon-in` is already installed from the main Webcmd repository, remove it
first to avoid duplicate command registrations:

```bash
webcmd plugin uninstall amazon-in
webcmd plugin install github:adot-7/webcmd-plugin-amazon-in
webcmd validate amazon-in
webcmd list -f json
```

Confirm that the listed `amazon-in` commands come from this plugin, then use the
same commands in Rachel as before:

```bash
webcmd amazon-in login
webcmd amazon-in whoami
webcmd amazon-in search "running shoes" --max-price 6000 -f json
webcmd amazon-in cart-add "B0FFTD9NS8" --size "9 UK" -f json
webcmd amazon-in cart -f json
```

`cart-add` is a write operation and must only run after Rachel receives an
explicit user confirmation. Checkout and payment remain separate guarded flows.

For local development of this repository:

```bash
webcmd plugin install file:///path/to/webcmd-plugin-amazon-in
```

## Commands

| Command | Description |
| --- | --- |
| `webcmd amazon-in checkout` | Prepare a guarded Amazon.in checkout with browser-only payment handoff |
| `webcmd amazon-in checkout-status` | Read the current Amazon.in checkout or payment state without clicking |
| `webcmd amazon-in cart-add` | Add one confirmed product variant to the authenticated cart |
| `webcmd amazon-in cart` | Read the authenticated cart |
| `webcmd amazon-in login` | Open amazon-in login |
| `webcmd amazon-in product` | Fetch the current Amazon.in price and selected product variant |
| `webcmd amazon-in search` | Search Amazon.in products with inclusive INR price bounds and images |
| `webcmd amazon-in whoami` | Show the current logged-in amazon-in account |
| `webcmd amazon-in wishlist` | Fetch current prices for products in the default Amazon.in wishlist |
