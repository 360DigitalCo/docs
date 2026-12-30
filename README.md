# 360 Documentation

The public documentation for [360](https://360-search.com), built with [Mintlify](https://mintlify.com).

These guides cover the 360 web platform, its apps and tools, account and privacy behavior, and the available desktop, Android, Orbit, CLI, and browser-extension downloads.

## Local preview

Install the Mintlify CLI:

~~~bash
npm install --global mint
~~~

From the repository root, start the local documentation server:

~~~bash
mint dev
~~~

Open the local preview at http://localhost:3000.

## Repository structure

- <code>index.mdx</code>, <code>quickstart.mdx</code>, and <code>installation.mdx</code>: overview and onboarding.
- <code>features/</code>: the main 360 experience.
- <code>tools/</code>: apps and utilities inside 360.
- <code>customization/</code>: appearance and interface preferences.
- <code>account/</code>: account and privacy guides.
- <code>downloads/</code>: platform-specific installation instructions.
- <code>help/</code>: common questions and support.
- <code>docs.json</code>: Mintlify theme and navigation configuration.

## Content standard

The V.4.0 release is the baseline reference for this documentation. The pages are written as ongoing product guides rather than release notes. When updating a page, verify behavior against the current 360 implementation and avoid carrying forward obsolete versions, links, features, or privacy claims.

## Publishing

The default branch is <code>main</code>. When the Mintlify GitHub App is connected to this repository, changes pushed to the default branch are deployed by Mintlify. Use the Mintlify dashboard to verify the connected repository and deployment status.
