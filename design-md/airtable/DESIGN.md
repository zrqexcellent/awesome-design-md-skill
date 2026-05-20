# Design System Inspired by airtable

> Source: https://getdesign.md/airtable/design-md

---

[execute_script] 成功
  Result: 1. Visual Theme & Atmosphere

Airtable's website is a clean, enterprise-friendly platform that communicates "sophisticated simplicity" through a white canvas with deep navy text (#181d26) and Airtable Blue (#1b61c9) as the primary interactive accent. The Haas font family (display + text variants) creates a Swiss-precision typography system with positive letter-spacing throughout.

Key Characteristics:

White canvas with deep navy text (#181d26)
Airtable Blue (#1b61c9) as primary CTA and link color
Haas + Haas Groot Disp dual font system
Positive letter-spacing on body text (0.08px–0.28px)
12px radius buttons, 16px–32px for cards
Multi-layer blue-tinted shadow: rgba(45,127,249,0.28) 0px 1px 3px
Semantic theme tokens: --theme_* CSS variable naming
2. Color Palette & Roles
Primary
Deep Navy (#181d26): Primary text
Airtable Blue (#1b61c9): CTA buttons, links
White (#ffffff): Primary surface
Spotlight (rgba(249,252,255,0.97)): --theme_button-text-spotlight
Semantic
Success Green (#006400): --theme_success-text
Weak Text (rgba(4,14,32,0.69)): --theme_text-weak
Secondary Active (rgba(7,12,20,0.82)): --theme_button-text-secondary-active
Neutral
Dark Gray (#333333): Secondary text
Mid Blue (#254fad): Link/accent blue variant
Border (#e0e2e6): Card borders
Light Surface (#f8fafc): Subtle surface
Shadows
Blue-tinted (rgba(0,0,0,0.32) 0px 0px 1px, rgba(0,0,0,0.08) 0px 0px 2px, rgba(45,127,249,0.28) 0px 1px 3px, rgba(0,0,0,0.06) 0px 0px 0px 0.5px inset)
Soft (rgba(15,48,106,0.05) 0px 0px 20px)
3. Typography Rules
Font Families
Primary: Haas, fallbacks: -apple-system, system-ui, Segoe UI, Roboto
Display: Haas Groot Disp, fallback: Haas
Hierarchy
Role	Font	Size	Weight	Line Height	Letter Spacing
Display Hero	Haas	48px	400	1.15	normal
Display Bold	Haas Groot Disp	48px	900	1.50	normal
Section Heading	Haas	40px	400	1.25	normal
Sub-heading	Haas	32px	400–500	1.15–1.25	normal
Card Title	Haas	24px	400	1.20–1.30	0.12px
Feature	Haas	20px	400	1.25–1.50	0.1px
Body	Haas	18px	400	1.35	0.18px
Body Medium	Haas	16px	500	1.30	0.08–0.16px
Button	Haas	16px	500	1.25–1.30	0.08px
Caption	Haas	14px	400–500	1.25–1.35	0.07–0.28px
4. Component Stylings
Buttons
Primary Blue: #1b61c9, white text, 16px 24px padding, 12px radius
White: white bg, #181d26 text, 12px radius, 1px border white
Cookie Consent: #1b61c9 bg, 2px radius (sharp)
Cards: 1px solid #e0e2e6, 16px–24px radius
Inputs: Standard Haas styling
5. Layout
Spacing: 1–48px (8px base)
Radius: 2px (small), 12px (buttons), 16px (cards), 24px (sections), 32px (large), 50% (circles)
6. Depth
Blue-tinted multi-layer shadow system
Soft ambient: rgba(15,48,106,0.05) 0px 0px 20px
7. Do's and Don'ts
Do: Use Airtable Blue for CTAs, Haas with positive tracking, 12px radius buttons
Don't: Skip positive letter-spacing, use heavy shadows
8. Responsive Behavior

Breakpoints: 425–1664px (23 breakpoints)

9. Agent Prompt Guide
Text: Deep Navy (#181d26)
CTA: Airtable Blue (#1b61c9)
Background: White (#ffffff)
Border: #e0e2e6
---
Title: Design System Inspired by Airtable
URL:   https://getdesign.md/airtable/design-md
---
Interactive elements (index[:]info):
0[:]a href="/" | getdesign.md
1[:]a href="/request" | Request private DESIGN.md
2[:]a href="/what-is-design-md" | What is DESIGN.md?
3[:]a href="/about" | About
4[:]a href="https://github.com/VoltAgent/awesome-design-md" | Star
—
5[:]a href="/auth" | Sign in
6[:]a href="/" | Back to designs
7[:]button
8[:]button | SAVE
9[:]button | Download for Claude Design
10[:]button | Live Preview
11[:]button | DESIGN.md
12[:]button | Copy
13[:]a href="https://github.com/VoltAgent/voltagent" | Maintained by VoltAgent team
14[:]a href="/terms" | Terms
15[:]a href="/privacy" | Privacy
16[:]button | Feedback
---
Page Text:
getdesign.md
Request private DESIGN.md
What is DESIGN.md?
About
Star
Sign in
Back to designs
Design System inspired by Airtable
Spreadsheet-database hybrid. Colorful, friendly, structured data aesthetic.
Usage
npx getdesign@latest add airtable
Run this command from your project root, then ask your AI assistant to use DESIGN.md for UI work.
SAVE
INSTALLS
2.6K
BOOKMARKED
181
Download for Claude Design
Not an official Airtable design system. A curated starting point for building airtable-like UIs with your AI coding agent.
Airtable keeps spreadsheet-database hybrid at the center and expresses it with colorful, friendly, structured data aesthetic. It is a strong fit for data management tools, colorful SaaS designs, and structured data UIs.
Preview
Live Preview
DESIGN.md
Copy
Design System Inspired by Airtable
1. Visual Theme & Atmosphere
Airtable's website is a clean, enterprise-friendly platform that communicates "sophisticated simplicity" through a white canvas with deep navy text (#181d26) and Airtable Blue (#1b61c9) as the primary interactive accent. The Haas font family (display + text variants) creates a Swiss-precision typography system with positive letter-spacing throughout.
Key Characteristics:
White canvas with deep navy text (#181d26)
Airtable Blue (#1b61c9) as primary CTA and link color
Haas + Haas Groot Disp dual font system
Positive letter-spacing on body text (0.08px–0.28px)
12px radius buttons, 16px–32px for cards
Multi-layer blue-tinted shadow: rgba(45,127,249,0.28) 0px 1px 3px
Semantic theme tokens: --theme_* CSS variable naming
2. Color Palette & Roles
Primary
Deep Navy (#181d26): Primary text
Airtable Blue (#1b61c9): CTA buttons, links
White (#ffffff): Primary surface
Spotlight (rgba(249,252,255,0.97)): --theme_button-text-spotlight
Semantic
Success Green (#006400): --theme_success-text
Weak Text (rgba(4,14,32,0.69)): --theme_text-weak
Secondary Active (rgba(7,12,20,0.82)): --theme_button-text-secondary-active
Neutral
Dark Gray (#333333): Secondary text
Mid Blue (#254fad): Link/accent blue variant
Border (#e0e2e6): Card borders
Light Surface (#f8fafc): Subtle surface
Shadows
Blue-tinted (rgba(0,0,0,0.32) 0px 0px 1px, rgba(0,0,0,0.08) 0px 0px 2px, rgba(45,127,249,0.28) 0px 1px 3px, rgba(0,0,0,0.06) 0px 0px 0px 0.5px inset)
Soft (rgba(15,48,106,0.05) 0px 0px 20px)
3. Typography Rules
Font Families
Primary: Haas, fallbacks: -apple-system, system-ui, Segoe UI, Roboto
Display: Haas Groot Disp, fallback: Haas
Hierarchy
Role	Font	Size	Weight	Line Height	Letter Spacing
Display Hero	Haas	48px	400	1.15	normal
Display Bold	Haas Groot Disp	48px	900	1.50	normal
Section Heading	Haas	40px	400	1.25	normal
Sub-heading	Haas	32px	400–500	1.15–1.25	normal
Card Title	Haas	24px	400	1.20–1.30	0.12px
Feature	Haas	20px	400	1.25–1.50	0.1px
Body	Haas	18px	400	1.35	0.18px
Body Medium	Haas	16px	500	1.30	0.08–0.16px
Button	Haas	16px	500	1.25–1.30	0.08px
Caption	Haas	14px	400–500	1.25–1.35	0.07–0.28px
4. Component Stylings
Buttons
Primary Blue: #1b61c9, white text, 16px 24px padding, 12px radius
White: white bg, #181d26 text, 12px radius, 1px border white
Cookie Consent: #1b61c9 bg, 2px radius (sharp)
Cards: 1px solid #e0e2e6, 16px–24px radius
Inputs: Standard Haas styling
5. Layout
Spacing: 1–48px (8px base)
Radius: 2px (small), 12px (buttons), 16px (cards), 24px (sections), 32px (large), 50% (circles)
6. Depth
Blue-tinted multi-layer shadow system
Soft ambient: rgba(15,48,106,0.05) 0px 0px 20px
7. Do's and Don'ts
Do: Use Airtable Blue for CTAs, Haas with positive tracking, 12px radius buttons
Don't: Skip positive letter-spacing, use heavy shadows
8. Responsive Behavior
Breakpoints: 425–1664px (23 breakpoints)
9. Agent Prompt Guide
Text: Deep Navy (#181d26)
CTA: Airtable Blue (#1b61c9)
Background: White (#ffffff)
Border: #e0e2e6
Maintained by VoltAgent team
getdesign.md
— Design system inspirations from popular websites. Drop one in, let AI build matching UI.
Terms
Privacy
Feedback