# Jiten Koundinye · Interactive Profile Card

I’m an aspiring Developer Relations Engineer who enjoys building software and helping others understand how it works. This responsive profile card brings my skills, education, and contact details together on one page.

[GitHub](https://github.com/Jitenkoundinye2004) · [LinkedIn](https://www.linkedin.com/in/jiten-koundinye/) · [Email](mailto:jitenkoundinyecse@gmail.com)

## Open the page

Download the repository, extract it if needed, and double-click [index.html](./index.html) to open it in a modern browser. If Windows hides file extensions, the file may appear as **index**.

The page uses HTML, CSS, inline SVG, and vanilla JavaScript. It works offline without a build step, server, or package installation. The GitHub and LinkedIn links need an internet connection.

## Explore the card

- **3D cover** — Move the pointer across the cover to tilt the icons. Click or tap an icon to spin it and reveal a caption about open source, code, or developer communities. Keyboard users can press Tab to focus an icon and Enter to activate it.
- **Motion controls** — Pause or resume the animation with the button in the lower-right corner of the cover. The animation starts paused if your device requests reduced motion.
- **Light and dark themes** — Use the sun and moon switch. The page remembers your choice in `localStorage` under `profile-theme` when browser storage is available.
- **Skills** — Python, JavaScript, and Git are always visible. **View More Skills** expands 16 additional skills grouped under development, community, speaking and teaching, and content and guides.
- **Contact** — Select the email address to copy it, or choose **Save Contact** to download `Jiten-Koundinye.vcf`. Open the file in a contacts app to import it.

## Customize the page

Open `index.html` in a text editor. Search for the selectors below, save your changes, and refresh the browser.

| What to change | Where to look |
| --- | --- |
| Name, role, and bio | `#name`, `.role`, and `.bio`. Also update the page title and portrait’s accessible label. |
| Contact details | `#email`, `#location`, and the links with IDs `github` and `linkedin`. Keep the location in `City, State, Country` order for the vCard. |
| Education | `.school`, `.degree`, and `.year` |
| Skills | The lists inside `.featured` and `.categories` |
| Theme colors | CSS variables in `:root` and `:root[data-theme="dark"]` |
| 3D icons and captions | The SVGs and `aria-label` values on the three `.key` buttons |

The vCard reads its details from the page. After editing the profile, download a fresh copy to check the exported information.

### Change the portrait

The current portrait is embedded in `index.html`, so you can share the page as a single file. Replacing [profile.jpeg](./profile.jpeg) alone won’t change the displayed photo.

To use the separate photo, find the **Embedded portrait** comment and replace the long `.avatar` rule immediately below it with this rule.

```css
.avatar { background-image: url("profile.jpeg"); }
```

If you use this option, keep `profile.jpeg` beside `index.html` when sharing or publishing the page.
