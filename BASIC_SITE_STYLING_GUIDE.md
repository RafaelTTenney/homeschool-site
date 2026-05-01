# Basic Site Styling Starter Guide

This guide gives you a simple way to create a default site style that you can reuse on every page.

The goal is not to make the final perfect design yet. The goal is to build one clean baseline so your site stops feeling random from page to page.

## The main idea

Instead of styling each page from scratch, create one shared stylesheet that handles:

- page background
- text styles
- spacing
- buttons
- cards
- forms
- mobile behavior

That is what your starter files now do:

- [public/index.html](/Users/Rafael/homeschool-site/public/index.html)
- [public/styles.css](/Users/Rafael/homeschool-site/public/styles.css)

## Best beginner approach

For this project, the safest starting point is:

- one color system
- one heading font style
- one body text style
- one spacing system
- one button style
- one card style

If you lock those in early, every new page becomes easier.

## Brainstormed design directions

Here are three good directions you could grow from:

### 1. Calm classroom

This is the direction I used for the starter code.

- warm paper background
- soft green brand color
- rounded cards
- clear spacing
- friendly and organized feeling

This works well for a homeschool site because it feels welcoming without looking childish.

### 2. Modern planner

- brighter white background
- navy or slate text
- sharper corners
- stronger borders
- more app-like layout

This would fit well if you want the site to feel more like a scheduling tool.

### 3. Notebook board

- cream background
- corkboard or sticky-note accent colors
- section boxes that feel like pinned notes
- playful headings

This could be fun, but it is easier to overdo. I would not start here unless you already know the visual direction you want.

## Why the CSS is organized this way

The stylesheet is broken into a few important layers.

### 1. Variables

At the top of `styles.css`, the `:root` section stores your main design choices.

Examples:

- `--bg`
- `--text`
- `--brand`
- `--radius-lg`

This is helpful because if you want to change the whole site later, you can often update a few variables instead of rewriting every rule.

### 2. Global defaults

These rules handle things like:

- `box-sizing`
- `body`
- `img`
- `a`
- form elements

This creates the universal coverage part. Even before you add many classes, the basic HTML elements already behave better.

### 3. Layout classes

Examples:

- `.site-shell`
- `.content-section`
- `.card-grid`
- `.preview-grid`

These control width, spacing, and responsiveness.

### 4. Reusable components

Examples:

- `.button`
- `.button-secondary`
- `.card`
- `.note`
- `.stack-form`

These are the building blocks you can reuse on future pages.

## How to use this on your next page

When you make a new page, use this pattern:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Your Page Title</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <div class="site-shell">
            <header class="site-header">
                <a class="brand" href="index.html">Homeschool Sync</a>
            </header>

            <main class="content-section">
                <section class="surface">
                    <p class="eyebrow">Section label</p>
                    <h1>Your page heading</h1>
                    <p>Your intro text goes here.</p>
                    <a class="button" href="#">Main action</a>
                </section>
            </main>
        </div>
    </body>
</html>
```

That means you are reusing the same styling language instead of inventing a new one on each page.

## Good beginner rules

- Put almost all shared styling in `styles.css`.
- Use classes for repeated patterns.
- Do not put large amounts of CSS directly inside each HTML page.
- Reuse the same spacing and button styles before inventing new ones.
- If two sections look similar, they should probably use the same class.

## Smart next upgrades

Once this default style is working, the next useful additions would be:

1. a shared page section for testimonials or parent updates
2. a shared card style for events or groups
3. a shared form page for login, signup, or contact
4. a color-coded status badge system
5. a second page using the same stylesheet to prove the system is reusable

## The most important lesson

A site starts feeling professional when the same rules repeat across the whole experience.

That means your next goal is not "make each page look unique."

Your next goal is "make each page look like it belongs to the same site."
