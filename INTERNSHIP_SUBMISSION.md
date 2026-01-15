# Task 1: Semantic HTML Personal Profile
**Candidate:** Yashvithaa Rani Kumar

## Overview
This submission fulfills all requirements for **Task 1: Build a Semantic HTML Personal Profile Page**.
The objective is to demonstrate a strong understanding of HTML5 semantics, document structure, and accessibility without relying on CSS or JavaScript.

## Scoping & Design Decisions
To strictly adhere to the task requirements, the content has been intentionally scoped to core profile information:
- **About Me**: A concise professional summary focused on technical aspirations.
- **Education**: Current academic background.
- **Skills**: Relevant technical competencies.
- **Contact**: Essential professional contact channels.

*Note: Additional sections such as “Experience” or “Hobbies” were intentionally omitted to maintain focus on semantic structure and task alignment.*

## Semantic Structure Explanation
| Element | Usage in this Project |
| :--- | :--- |
| `<header>` | Contains the primary identity and introductory content. |
| `<nav>` | Wraps internal anchor links to define the main navigation block. |
| `<main>` | Encapsulates the unique content of the page, excluding header and footer. |
| `<section>` | Groups thematically related content (e.g., Education, Skills). |
| `<article>` | Used for self-contained content blocks that can stand independently. |
| `<address>` | Semantic standard for wrapping author contact information. |

## Accessibility Features
- **Landmarks**: Use of semantic landmarks (`header`, `nav`, `main`) to support screen reader navigation.
- **Hierarchy**: Strict heading order (`h1` → `h2` → `h3`) for logical structure.
- **Alt Text**: Meaningful descriptive text provided for the profile image.

## How to Run
Open `index.html` in any modern web browser.
