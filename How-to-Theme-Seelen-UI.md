# Seelen UI: Theming Guide
Seelen UI makes it easy to customize the look of it's UI with it's powerful theme system. This guide will walk you through the **basics of how it works**, **how to create your own themes** and **how to edit themes** - as simple as possible for those unexpierenced in coding.

 ↳ **But, FIRST**, note that a theme is **NOT a plugin** or any of the other things! Many seem use the word "plugin" as the umbrella term for everything **but in the case of Seelen UI**, do not do so! (*Especially when asking for help.*) Everything is categorized specifically and they are NOT the same. 

 ↳ **Second**, be aware that seelen has a special debug version! This version lets you:
```yaml
➙ Inspect elements just like a web page (Focus on either the toolbar or dock and Ctrl+Shift+I to open Dev Tools)
➙ See live HTML/CSS changes
➙ Test theme modifications instantly
➙ Debug styling issues easily
```
✦ Download it from the latest [Nightly Release](https://seelen.io/apps/seelen-ui/releases/nightly) on GitHub (*file ending with* -debug.exe). And, [Click Here](https://seelen.io/blog/seelen-ui-nightly) to learn about nightly builds.

---

### HOW DOES IT ALL WORK?
◈ **Think of Seelen UI themes like layers of paint. You can apply multiple themes at once, and just like painting, the order matters!**

 ↳ With that in mind, there are three ways themes can be packaged:

  **1.** Single Theme File (**.yml / .yaml** - This is the way we'll go through)

  **2.** Theme Folder (**Bundled files** - Refer to the theme folder structure below)

  **3.** Compressed Theme (**.slu** - Seelen UI format. You'll notice downloads from the site are in this form as the site converts to .slu upon upload)

「 **Folder Structure** 」
```yaml
├── YourThemeFolder             # the name of the folder doesn't matter
│   ├── theme.yml               # Theme metadata file
│   └── seelen                  # creator's username of widgets inside
│       ├── fancy-toolbar.css   # resource's name + css extension
│       └── window-manager.scss # supports SCSS too!
├── CompactTheme.yml            # Theme metadata file with styles inside
└── CompressedTheme.slu         # Special file format used on Seelen UI
```
 ➙ **C:\Users\{YOUR_USERNAME}\AppData\Roaming\com.seelen.seelen-ui\themes** - This is where all your themes should go.

---

### HOW DO YOU GO ABOUT CREATING A THEME?
◈ **As all great things,** you do not need to start from scratch. Before looking through the below guide, take note of these:

 ↳ Reference [Seelen's Default Themes](https://github.com/eythaann/Seelen-UI/tree/master/static/themes) to get and learn most of the available classnames you can use when creating your theme without having to install the debug version of seelen.

 ↳ Reference [User Uploaded Themes](https://seelen.io/resources) on the site for inspiration and look through there codes to learn and understand more advanced usage - How you can look through those .slu will be covered in the *how to edit themes* section.

---

**1. Create a .yml / .yaml file** in the themes folder (or wherever you'd like) and open it up with your preferred text/code editor. Keep in mind that **PROPER Spacing** is very important throughout! and start by defining the metadata as shown below:

「 **Theme File Metadata Structure** 」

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
 ↳ **Note**: You dont have to do this manually. The [Resource Creator Tool](https://seelen.io/resources/eythaann/resource-creator-tool) widget on the site can add mtl translations for all supported languages to your theme.

↪ **Tags** allow for filtering/easy identification. *weg* is the dock, *toolbar* is the topbar.

↪ **AppTargetVersion** should be set to the latest Seelen UI version at the time of creating.

✦ **Note**: The metadata you define here will be overriden by what you set on the site if/when uploading.

---

「 **Adding Settings to your theme** 」

 ↳ This is something to take note of early while making your theme. You can make it so certain values are customizable from within seelen settings by creating variables with the relevant code which you can then use in your theme's styles section. 
```yaml
  ...
  appTargetVersion:
    - 2
    - 3
    - 8
settings:
  - syntax: <string>
    label:
      en: "Transitions Control"
    name: '--example-transitions'
    initialValue: 'transform 350ms ease, border-color 200ms ease'

  - syntax: <length>
    label:
      en: "Border Width"
    name: '--example-border-width'
    initialValue: 2
    initialValueUnit: 'px'

  - syntax: <color>
    label:
      en: "Background Color"
    name: '--example-background-color'
    initialValue: '#222222D9'

  - syntax: <number>
    label:
      en: "Opacity"
    name: '--example-opacity'
    initialValue: 0.85
```