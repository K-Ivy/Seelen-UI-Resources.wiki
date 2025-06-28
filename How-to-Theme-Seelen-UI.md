# Seelen UI: Theming Guide
Seelen UI theming is done via **CSS**. This guide will walk you through the **basics of how it works**, **how to create your own themes** and **how to edit themes** - as simple as possible for those unexpierenced in coding.

 ↳ **But, FIRST**, note that a theme is **NOT a plugin** or part of seelen's other features! Many seem use the word "plugin" as the umbrella term for everything **but in the case of Seelen UI**, do not do so (*especially when asking for help*). Everything is categorized specifically as they are not the same.

 ↳ **Second**, be aware that seelen has a special debug version! This version lets you:
```yaml
➙ Inspect elements just like a web page
   ↳ When installed and launched, focus on either the toolbar or dock and do Ctrl+Shift+I
➙ See live HTML/CSS changes
➙ Test theme modifications instantly
➙ Debug styling issues easily
```
  ✦ Download it from the latest [Nightly Release](https://seelen.io/apps/seelen-ui/releases/nightly) on GitHub (*file ending with* -debug.exe). Also, if your curious, [Click Here](https://seelen.io/blog/seelen-ui-nightly) to learn more about nightly builds.

---

### HOW DOES IT ALL WORK?
◈ **Think of Seelen UI themes like layers of paint. You can apply multiple themes at once, and just like painting, the order matters!**

 ↳ With that in mind, there are three ways themes can be and are packaged:

  **1.** Single Theme File (**.yml** - This is the way we'll go through and what you should submit to the site).

  **2.** Theme Folder (Series of **bundled** files - refer to the *folder structure* below).

  **3.** Compressed Theme (**.slu** - Seelen UI format. You'll notice downloads from the site are in this form. The site converts to .slu upon upload. Users are not meant to do it themselves).

「 **Folder Structure** 」
```yaml
├── YourThemeFolder             # the name of the folder doesn't matter
│   ├── theme.yml               # Theme metadata file
│   └── seelen                  # creator's username of widgets inside
│       ├── fancy-toolbar.css   # resource's name + css extension
│       └── window-manager.scss # supports SCSS too!
├── CompactTheme.yml            # Theme metadata file with styles inside
└── CompressedTheme.slu         # Seelen UI's own file format
```
  ➙ **C:\Users\{YOUR_USERNAME}\AppData\Roaming\com.seelen.seelen-ui\themes** - This is where all your themes should go.

---

### HOW DO YOU GO ABOUT CREATING A THEME?
◈ **As all great things, you do not need to start from scratch. Before looking through the below guide, take note of these:**

 ↳ Reference [Seelen's Default Themes](https://github.com/eythaann/Seelen-UI/tree/master/static/themes) to get and learn most of the available classnames you can use when creating your theme without having to install the debug version of seelen.

 ↳ Reference [User Uploaded Themes](https://seelen.io/resources) on the site for inspiration and look through there codes to learn and understand more advanced usage - how you can look through these .slu will be covered in the *how to edit themes* section.

---
 **1. To start, create a .yml file** in the themes folder (or wherever you'd like) and open it up with your preferred text/code editor.

 ↳ Now define the metadata as shown below:

「 **Theme Metadata** 」

```yaml
id: "@yourname/theme-id"
metadata:
  displayName: "Your Theme Name"
  description: "What your theme does"
  author: "Your Name"
  tags: ['weg', 'toolbar']
  appTargetVersion:
    - 2
    - 3
    - 8
```
 ↪ **ID** is your theme's *Friendly Identifier*. Make it unique.

 ↪ **Displayname / Description** can be set as above or if you want to add language translations, like so:
```yaml
  ...
  displayName:
    en: Your Theme Name
    eu: Your Theme Name Translated
  description:
    en: What your theme does
    ko: What your theme does translated
    cs: >-
      What your theme does
      translated.
  ...
```
    ✦ **Note**: You dont have to do this manually. The [Resource Creator Tool](https://seelen.io/resources/eythaann/resource-creator-tool) can add mtl translations for you.

 ↪ **Tags** allow for easier identification. *weg* here is the dock, and *toolbar* is the topbar.

 ↪ **AppTargetVersion** should be set to the latest Seelen UI version at the time of creating.

 ➙ The relevant metadata you define here will be overriden by what you set on the site if/when uploading.

---
 **2. After metadata, comes settings**. This is optional, but what it allows is making your theme customizable from within *Seelen Settings* without you or users of your theme having to touch the theme file. Of course, this is something you build up as you are writing the code for your theme, but **note this early**.

 ↳ So how does it work? Simply, instead of hardcoding values, you define variables whose values you'll have be the snippets of code you want to be changeable.

  ↪ **Available Syntax Types:**
- `<string>` - Most flexible. Can be used for any plain text or value.
- `<number>` - For numeric values, without units.
- `<length>` - For numeric values, with units (px, em, rem, etc.)
- `<color>`   - For css valid colors.

  ↳ Here's how they are defined:

 「 **Theme Settings** 」
```yaml
  ...
  appTargetVersion:
    - 2
    - 3
    - 8
settings:
  - syntax: <color>
    label:
      en: "Example Color"
    name: '--example-color-var'
    initialValue: '#def8ffdc'
  - syntax: <length>
    label:
      en: "Example Length"
    name: '--example-length-var'
    initialValue: 2
    initialValueUnit: 'px'
  - syntax: <number>
    label:
      en: "Example Number"
    name: '--example-number-var'
    initialValue: 600
  - syntax: <string>
    label:
      en: "Example String"
    name: '--example-string-var'
    initialValue: 'grayscale(0%) opacity(1.0) saturate(1.0)'
```
  ↳ **Usage examples:**

```css
.taskbar {
  ...
  .taskbar-bg-layer-2 {
    background-color: var(--example-color-var); /* Dock's main BG */
    border: var(--example-length-var) solid var(--example-secondary-color-var); /* Adds border around dock */
  }
}
...
.ft-bar-item {
  font-weight: var(--example-number-var); /* Font line thickness */
}
...
.weg-item {
  .weg-item-icon {
    filter: var(--example-string-var, grayscale(0%) opacity(1.0) saturate(1.0));
  }
}
```
  ✦ **Note**: For "string" settings, adding a fallback as shown above is good. Everything after the "**,**" is considered part of the fallback, so just put the code snippet like so. This way, if when changing the value in Seelen Settings, the code snippet becomes invalid, it doesn't break.
