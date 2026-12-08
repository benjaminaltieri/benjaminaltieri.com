Role: Act as a Senior Frontend Engineer and Zola (Static Site Generator) Expert.

Context: I am a software engineer (Cloud Infrastructure & Embedded Systems) looking to professionalize my personal website. The site is built with Zola and currently uses the zerm theme. The current codebase is located at benjaminaltieri/benjaminaltieri.com.

Objective: Review the codebase and provide specific code changes to elevate the site from a "default theme" look to a polished, professional "Engineer/Builder" aesthetic.

Design Constraints:

Style: Clean, minimalist, and technical. Avoid "jokey" elements (like binary rain) or self-deprecation.

Typography: Use a high-quality monospace font (e.g., JetBrains Mono, Fira Code) for headings (h1-h6) to signal "code," but keep body text in a clean sans-serif (e.g., Inter) for readability.

Architecture: Do not modify the themes/ folder directly. Suggest standard Zola overrides (e.g., creating local templates/ files).

Please perform the following 4 specific tasks. For each, provide the Rationale (Why) and the Implementation (Code):

Task 1: Footer Overhaul

Goal: Remove the default "Theme made by..." credit.

Action: Provide the HTML for a custom templates/partials/footer.html that overrides the theme default. It should include a dynamic copyright year and a simple "Built with Zola" link.

Task 2: Content Strategy & Taxonomy

Goal: Move away from generic "tags" to a portfolio structure.

Action: Review config.toml. Suggest how to configure taxonomies to support "Stack" or "Technologies" so I can tag posts/projects with specific tools (e.g., "Rust," "BigQuery").

Task 3: Typography & CSS Injection

Goal: Implement the "Coder" aesthetic without it looking messy.

Action: Provide the SCSS/CSS code to import a monospace font from Google Fonts and apply it only to headers and navigation links. Show me exactly where to place this file (e.g., sass/custom.scss) and how to link it in the head if the theme doesn't support automatic SCSS injection.

Task 4: "About" Page Audit

Goal: Professionalism check.

Action: Review content/about.md. Flag any language that sounds like "placeholder" text or self-deprecation (e.g., "mostly a placeholder," "I haven't done much here") and suggest a professional rewrite that focuses on my background in Cloud Infrastructure and Embedded Systems.

