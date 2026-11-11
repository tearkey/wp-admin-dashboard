# Theme Parts live editing and AI copy

## What will change
- Make header navigation labels and destinations, footer column headings and links, and CTA text/destinations editable inline in the live template preview.
- Add a brief field and generate action for content-part templates; generated heading/body copy will update the selected part and preview.
- Keep AI prompts, credentials, and model requests server-side through Lovable AI Gateway, with clear error feedback.

## Technical approach
- Extend the shared live-edit controls and theme preview rendering so link labels and destinations update the saved theme configuration.
- Add a validated TanStack server function using the default OpenAI Responses model and strict structured output; call it from the Theme Parts screen.
- Preserve the current token-based styles and existing local theme persistence.

## Verification
- Check generated output handling and inline edit values in the browser, then review build diagnostics and focused type/lint checks.
