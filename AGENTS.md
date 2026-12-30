# 360 Documentation Instructions

This repository contains the public Mintlify documentation for the 360 platform.

## Source of truth

- Use the 360 V.4.0 release notes as the initial inventory of the 4.0 product.
- Verify current behavior against the matching implementation in the 360 repository's <code>4.0</code> branch when source is available.
- Use the official V.4.0 release page for exact downloadable assets: https://github.com/360DigitalCo/360/releases/tag/V.4.0
- For the terminal client, use https://github.com/360DigitalCo/360-CLI.
- For Android-specific behavior, use https://github.com/360DigitalCo/360ForAndroid.
- Treat the live app directory as the active app catalog: https://360-search.com/apps.
- Never infer a feature from a product name, roadmap item, hidden file, or old documentation page.

## Documentation approach

- Write user-facing instructions for how 360 works, not a changelog or a list of what is new.
- Treat V.4.0 as the baseline product reference, then describe features in timeless, task-oriented language.
- Prefer complete workflows, requirements, limits, and troubleshooting steps over promotional copy.
- Avoid claims such as "completely anonymous", "never collected", "end-to-end encrypted", or "instant" unless the current implementation supports the exact claim.
- Explain when a feature depends on an account, browser permission, external provider, or network connection.
- Do not document retired products as active. Aurora, DegreeSNS, and 360Canvas are being sunset in the V4 transition.
- Do not hard-code the word "latest" beside a version-specific download. Link the versioned V.4.0 release and the dynamic 360 download page separately.
- Keep current route names and product names consistent with the website. 360 is the product; 360Digital, Co. is the project publisher.
- Use direct, concise language. Address the reader as "you". Use sentence case headings.
- Bold interface labels. Use code formatting for commands, filenames, and paths.
- Keep security boundaries clear. Chat is encrypted in transit and at rest, but end-to-end encryption is not active. The Search proxy viewer does not make activity invisible to 360 or service providers involved in a request.

## Mintlify conventions

- Pages are MDX files with YAML frontmatter.
- Navigation and global site settings live in <code>docs.json</code>.
- Reuse Mintlify components already used in this repository, including <code>CardGroup</code>, <code>Card</code>, <code>Steps</code>, <code>Step</code>, <code>Note</code>, <code>Tip</code>, <code>Warning</code>, <code>Info</code>, <code>Tabs</code>, <code>Tab</code>, <code>AccordionGroup</code>, and <code>Accordion</code>.
- Keep local links aligned with <code>docs.json</code>. Do not leave links to deleted or renamed pages.
- Keep the page frontmatter title, sidebar title, and description useful and distinct.
- Preview changes from the repository root with <code>mint dev</code>. Do not claim the site builds or deploys unless you actually ran the relevant check.
- The Mintlify GitHub App must be connected for pushes to the default branch to deploy automatically.
