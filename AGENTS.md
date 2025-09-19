# AGENTS.md for slidev-workspace
This file is for the AI Agents.

## Overview
This repository is for creating Slidev presentations. It is intended to be used either on local development environments or via GitHub Codespaces.

## Repository Structure
This repository is mono-repo with `slides/` directory for markdown slide files and other configuration files.

## Slidev Theme
This repo uses `slidev-theme-ptna` as a theme. This theme has pre-defined layouts as well as custom components for charts and diagrams.

## About Slidev
Slidev is a tool for creating presentations using markdown. You can integrate easily with Vue components.
Also it has a built-in animation features, such as `v-click`

If you have a capability to access the internet, check `https://sli.dev/llms.txt` and related documents whenever you want to gather information about Slidev.

## Development Guides
0. Decide what you make
Before working on the markdown files, it is important to understand what kind of slides you want to create.
Ask the user about the purpose, audience, structure, and any specific content or themes they want to include.

1. Understand the example
Check `slides/examples/` for an example of using the `ptna` theme.

2. Create your own slides
Create your own markdown files under `slides/` directory.

3. Create a slides.
4. Run the slides
Run the slides using `pnpm slidev slides/<slide-name>.md`.

## Tips
- PTNA theme provides chart components. Check `slides/examples/chart.md` for examples.
- Use Slidev animations effectively to enhance your presentation.

## Animation Reference
### 1. Built-in Transitions

These are the standard transition names provided by Slidev. You can use them immediately by specifying them in the frontmatter.

| Transition Name | Description of the Animation                                       |
|:----------------|:-------------------------------------------------------------------|
| `slide-left`    | **(Default)** The new slide enters from the right, and the old slide exits to the left. |
| `slide-right`   | The new slide enters from the left, and the old slide exits to the right. |
| `slide-up`      | The new slide enters from the bottom, and the old slide exits to the top.   |
| `slide-down`    | The new slide enters from the top, and the old slide exits to the bottom. |
| `fade`          | The old slide fades out, and the new slide fades in.               |
| `zoom`          | The old slide zooms out as it disappears, and the new slide zooms in as it appears. |
| `none`          | Disables the transition effect.                                    |

---

### 2. How to Use Transitions

You can configure these transitions in the Frontmatter (the section enclosed by `---`) at the beginning of your slides.

#### **A. Applying to the Entire Presentation (Global Setting)**

If you specify the `transition` property in the Frontmatter of the very first slide, that effect will be applied to all slides.

**Example:** Make all slides use the `fade` effect.
```yaml
---
transition: fade
---

# Slide 1

This slide will appear with a fade effect.

---

# Slide 2

This one will also use the fade effect.
```

#### **B. Applying to a Specific Slide (Local Setting)**

You can override the global setting by specifying `transition` in the Frontmatter of an individual slide. This will change the transition *to* that specific slide.

**Example:** The global setting is `slide-left`, but the second slide appears with a `zoom` effect.
```yaml
---
# The global setting remains the default (slide-left)
---

# Slide 1

---
transition: zoom
---

# Slide 2

This slide will appear with a zoom animation.
```

---

### 3. Custom Transitions

In addition to the built-in presets, you can create your own unique transitions by defining your own CSS. This allows for more complex animations like rotations, flips, blurs, and more.

#### **How to Create:**

1.  **Define the CSS**: Use Vue's transition classes (e.g., `.{name}-enter-from`, `.{name}-enter-to`, etc.) to define the animation rules.
2.  **Specify in Frontmatter**: Use the custom `{name}` you defined as the value for the `transition` property.

**Example:** Creating a custom "flip" effect.

First, add the following CSS to your `style.css` file or within a `<style>` tag in your slide:

```css
/* Define a transition named "flip" */
.flip-enter-active,
.flip-leave-active {
  transition: transform 0.8s;
}

.flip-enter-from,
.flip-leave-to {
  transform: rotateY(180deg);
  opacity: 0;
}
```

Next, specify `flip` in the Frontmatter of the slide where you want to use it:

```yaml
---
transition: flip
---

# Custom Transition

This slide will appear with a flip animation.
```

This flexibility allows you to customize slide transitions to be anything from simple and professional to highly creative and dynamic.

## Notes
Here's a few points to bear in mind when creating slides.

### Table of Contents Layout
The `table-of-contents` layout is a special layout that automatically generates a table of contents

```md
---
layout: table-of-contents
---
<!-- No need to add # 目次 etc.>
```

### Two Column Layout
The `two-column` layout allows you to create a two-column slide.

```md
---
layout: two-column
---
# Center

::left::
# Left Column

Content for the left column goes here.

::right::
# Right Column
Content for the right column goes here.
```