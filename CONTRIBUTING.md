# Contribute to the documentation

Thank you for your interest in contributing to our documentation! Whether you're fixing a typo, improving an explanation, or adding an entirely new guide, every contribution helps our users succeed.

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it before participating. We are committed to providing a welcoming and inclusive environment for everyone.

## What we're looking for

We welcome many types of contributions:

- **Fix errors and typos** — Spot something wrong? Submit a quick fix.
- **Improve clarity** — Rewrite confusing sections to be easier to understand.
- **Add or update guides** — Create new how-to guides, tutorials, or walkthroughs.
- **Enhance code examples** — Add, correct, or improve code samples and snippets.
- **Expand the API reference** — Document new endpoints or improve existing API docs.
- **Improve navigation and structure** — Suggest better page organization or information architecture.
- **Report documentation issues** — Open an issue if something is inaccurate, missing, or unclear.

## How to contribute

### Option 1: Edit directly on GitHub

1. Navigate to the page you want to edit.
2. Click the **Edit this file** button (the pencil icon).
3. Make your changes and submit a pull request.

This is the fastest way to fix typos or make small improvements.

### Option 2: Local development

1. Fork and clone this repository.
2. Install the Mintlify CLI: `npm i -g mint`
3. Create a branch for your changes.
4. Make your edits to the relevant `.mdx` files.
5. Navigate to the docs directory and run `mint dev`.
6. Preview your changes at `http://localhost:3000`.
7. Run `mint broken-links` to verify no links are broken.
8. Commit your changes and submit a pull request.

For more details on local development, see our [development guide](development.mdx).

## Writing guidelines

### Voice and tone

- **Use active voice**: Write "Run the command" instead of "The command should be run."
- **Address the reader directly**: Use "you" and "your" instead of "the user" or "one."
- **Be concise**: Aim for one idea per sentence. Cut unnecessary words.
- **Lead with the goal**: Start instructions with what the reader wants to accomplish, then explain how.

### Formatting

- Use **sentence case** for all headings (capitalize only the first word and proper nouns).
- **Bold** UI element names: Click **Settings**, then select **API Keys**.
- Use `code formatting` for file names, commands, paths, environment variables, and inline code references.
- Use consistent terminology throughout. Don't alternate between synonyms for the same concept.

### Content structure

- **Include examples**: Show, don't just tell. Add code samples or screenshots where they help.
- **Use Mintlify components**: Leverage built-in components like `<Steps>`, `<Accordion>`, `<Card>`, `<Tip>`, `<Note>`, and `<Warning>` to structure content clearly.
- **Keep pages focused**: Each page should cover one topic. If a page is getting long, consider splitting it.
- **Add frontmatter**: Every MDX page must include YAML frontmatter with at least `title` and `description`.

  ```yaml
  ---
  title: "Your page title"
  description: "A brief description of the page content"
  ---
  ```

## Pull request process

1. Make sure your changes follow the writing guidelines above.
2. Verify your changes render correctly with `mint dev`.
3. Run `mint broken-links` to check for broken links.
4. Submit your pull request with a clear description of what you changed and why.
5. A maintainer will review your PR. We may suggest edits for clarity, style, or accuracy.

## Reporting issues

If you find a problem but don't have time to fix it, please [open an issue](https://github.com/maxtogocman/docs/issues/new). Include:

- A link to the affected page (or the file path).
- A description of what's wrong or what could be improved.
- If applicable, a suggestion for the fix.

## Questions?

If you're unsure about anything, feel free to [open an issue](https://github.com/maxtogocman/docs/issues/new) and ask. We're happy to help you get started.
