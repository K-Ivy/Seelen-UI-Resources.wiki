### How to 'Combine' Toolbar Modules
- _**First** Position them_. **_And then_** simply play with border-radius and margin to combine. 

... ![image](https://github.com/user-attachments/assets/d081e35d-02e8-4182-9465-24d2d95b45df)

---

**- As an example, I'll combine the "User Folder" module, a “-” Seperator and the "Notifications" Module.** (_As shown in the above image_)

**> User Folder**: On the _left-side_
```
    .ft-bar-item#\@default\/user-folder { /* selector */
      border-right: none;
      border-top-right-radius: 0px;
      border-bottom-right-radius: 0px;
      padding-right: 0.7px; /* light padding */
    }
```

**Seperator**: In the _middle_

- _**You have to use the debug version**_ to get the **ID** of the default seperators and anything added with "Add Custom Text Item" option in module menu.

- Or if you dont want to get the debug version, you can just make a plugin that just prints text and use it's selector instead.

<details>
<summary>↳ Plugin Example</summary>

```
id: '@custom/text'
icon: MdCenterFocusWeak
target: '@seelen/fancy-toolbar'
plugin:
  type: generic
  template: 'return "//";'
  style:
     flexShrink: 0
```

</details> 

```
    .ft-bar-item[id="4672fe31-42ad-4f03-93dd-24f16bd7f584"] {
      border-right: none;
      border-left: none;
      border-top-right-radius: 0px;
      border-bottom-right-radius: 0px;
      border-top-left-radius: 0px;
      border-bottom-left-radius: 0px;
      margin-left: -9px;
      /* Padding for spacing */
      padding-left: 4px;
      padding-right: 2px;
    }
```
- As a bonus: This is how you can move the text/symbol you are using for alignment
```
    .ft-bar-item[id="4672fe31-42ad-4f03-93dd-24f16bd7f584"] .ft-bar-item-content span {
      position: relative;
      top: 1px; /* down 1px */
    }
```

**Notifications**: On the _right-side_

    .ft-bar-item#\@default\/notifications { /* selector */
      border-left: none;
      border-top-left-radius: 0px;
      border-bottom-left-radius: 0px;
      margin-left: -6px;
      /* extra space control */
      padding-left: 0px;
      padding-right: 7px;
    }
