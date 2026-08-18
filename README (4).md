# Login Form

A simple, responsive login page built with plain HTML and CSS.

## Preview

A centered login card over a dark, semi-transparent hex-pattern background, featuring email/password inputs, a gradient "Login Now" button, social login icons, and sign-up/forgot-password links.

## Features

- Responsive layout (adapts for screens under 500px wide)
- Email and password input fields with focus styling
- "Forgot Password?" link
- Gradient-styled login button with hover effect
- Social login buttons (Google, Facebook placeholders)
- "Not a member? Signup Now" link
- Full-page background image with dark overlay for contrast

## File Structure

```
├── ex_pr.html      # Main HTML file (structure + inline CSS)
└── README.md        # Project documentation
```

> Note: The original file references an external stylesheet (`./ex.pr_files/style.css`), but all styling is already included inline via a `<style>` block in the `<head>`, so the page works standalone even without that file.

## How to Use

1. Download `ex_pr.html`.
2. Open it directly in any modern web browser (double-click the file, or right-click → Open With → your browser).
3. No build steps, dependencies, or server required — it's a static page.

## Customization

| What to change            | Where to look                              |
|----------------------------|---------------------------------------------|
| Colors / gradient           | `.login-btn`, `.login-box h1`, `.social-btn` CSS rules |
| Background image            | `body { background: ... url("...") }`      |
| Button/link destinations    | `href="file:///..."` attributes — replace with real routes |
| Form submission behavior    | Currently static (no JS) — add a `<form>` and JS/backend logic to make it functional |

## Known Limitations

- The Login button, Forgot Password link, social icons, and Signup link are **not functional** — they currently link to a local file path placeholder and have no JavaScript or backend behind them.
- Inputs are not wrapped in a `<form>` tag, so there's no submission handling yet.
- The background image is loaded from an external URL (pngtree.com) — for production use, consider hosting the image yourself to avoid broken links or licensing issues.

## Tech Stack

- HTML5
- CSS3 (Flexbox, media queries, linear gradients)
