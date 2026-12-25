# Locked Page Card

A Home Assistant dashboard card that shows an encrypted page.

`dist/page.bin` is encrypted with AES-256-GCM. The key isn't in this repository: it goes in the card's settings, so the page only opens inside a dashboard that has it.

```yaml
type: custom:locked-page-card
key: <your key>
```
