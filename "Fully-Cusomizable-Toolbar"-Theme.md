# Do not use the below utill updated theme is releashed (updating and creating presets)! (sometime after seelen v.2.4.10)

### How to apply a preset
╰╴ First, **CLOSE** out of Seelen UI and:

・**Open** > "C:\Users\USER\AppData\Roaming\com.seelen.seelen-ui\settings.json"

・**Find** > `"@k-ivy/kivy-custom-ftbr": {}` (If values present, you can manually clear or clear it by reseting all values to default from theme settings),

・**Replace** with a preset from below, save, and launch back in. **Ensure proper indentation is kept!**

# Dark Mode

♦ **Floating** (Default)

<img width="986" height="25" alt="a" src="https://github.com/user-attachments/assets/fc9beb55-26f2-434c-9208-0d7254133605" />

♦ **Floating - No Rounding**

<img width="986" height="25" alt="b" src="https://github.com/user-attachments/assets/637ce62b-d3b9-43e1-bb50-3d99fe38f899" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>    "@k-ivy/kivy-custom-ftbr": {
>      "--active-name-num-work-bdr-radius-botl": "0px",
>      "--active-name-num-work-bdr-radius-botl-state": "0px",
>      "--active-name-num-work-bdr-radius-botr": "0px",
>      "--active-name-num-work-bdr-radius-botr-state": "0px",
>      "--active-name-num-work-bdr-radius-topl": "0px",
>      "--active-name-num-work-bdr-radius-topl-state": "0px",
>      "--active-name-num-work-bdr-radius-topr": "0px",
>      "--active-name-num-work-bdr-radius-topr-state": "0px",
>      "--centerg-bottom-left-border-radius": "0px",
>      "--centerg-bottom-left-border-radius-hovered": "0px",
>      "--centerg-bottom-right-border-radius": "0px",
>      "--centerg-bottom-right-border-radius-hovered": "0px",
>      "--centerg-graphic-radius-subcorr": "0px",
>      "--centerg-top-left-border-radius": "0px",
>      "--centerg-top-left-border-radius-hovered": "0px",
>      "--centerg-top-right-border-radius": "0px",
>      "--centerg-top-right-border-radius-hovered": "0px",
>      "--dotted-basel-bdr-radius-botl": "0px",
>      "--dotted-basel-bdr-radius-botl-state": "0px",
>      "--dotted-basel-bdr-radius-botr": "0px",
>      "--dotted-basel-bdr-radius-botr-state": "0px",
>      "--dotted-basel-bdr-radius-topl": "0px",
>      "--dotted-basel-bdr-radius-topl-state": "0px",
>      "--dotted-basel-bdr-radius-topr": "0px",
>      "--dotted-basel-bdr-radius-topr-state": "0px",
>      "--dotted-elem-active-rounding": "0px",
>      "--dotted-elem-active-rounding-state": "0px",
>      "--dotted-elem-inactive-rounding": "0px",
>      "--dotted-elem-inactive-rounding-state": "0px",
>      "--ftbr-bottom-left-border-radius": "0px",
>      "--ftbr-bottom-left-border-radius-hovered": "0px",
>      "--ftbr-bottom-right-border-radius": "0px",
>      "--ftbr-bottom-right-border-radius-hovered": "0px",
>      "--ftbr-force-mtbr-bdr-bg-bla": "0px",
>      "--ftbr-force-mtbr-bdr-bg-bra": "0px",
>      "--ftbr-force-mtbr-bdr-bg-tla": "0px",
>      "--ftbr-force-mtbr-bdr-bg-tra": "0px",
>      "--ftbr-force-mtbr-bdr-center-bla": "0px",
>      "--ftbr-force-mtbr-bdr-center-bra": "0px",
>      "--ftbr-force-mtbr-bdr-center-tla": "0px",
>      "--ftbr-force-mtbr-bdr-center-tra": "0px",
>      "--ftbr-force-mtbr-bdr-left-bla": "0px",
>      "--ftbr-force-mtbr-bdr-left-bra": "0px",
>      "--ftbr-force-mtbr-bdr-left-tla": "0px",
>      "--ftbr-force-mtbr-bdr-left-tra": "0px",
>      "--ftbr-force-mtbr-bdr-right-bla": "0px",
>      "--ftbr-force-mtbr-bdr-right-bra": "0px",
>      "--ftbr-force-mtbr-bdr-right-tla": "0px",
>      "--ftbr-force-mtbr-bdr-right-tra": "0px",
>      "--ftbr-toolbar-userhome-pfp-rounding": "0px",
>      "--ftbr-top-left-border-radius": "0px",
>      "--ftbr-top-left-border-radius-hovered": "0px",
>      "--ftbr-top-right-border-radius": "0px",
>      "--ftbr-top-right-border-radius-hovered": "0px",
>      "--inactive-name-num-work-bdr-radius-botl": "0px",
>      "--inactive-name-num-work-bdr-radius-botl-state": "0px",
>      "--inactive-name-num-work-bdr-radius-botr": "0px",
>      "--inactive-name-num-work-bdr-radius-botr-state": "0px",
>      "--inactive-name-num-work-bdr-radius-topl": "0px",
>      "--inactive-name-num-work-bdr-radius-topl-state": "0px",
>      "--inactive-name-num-work-bdr-radius-topr": "0px",
>      "--inactive-name-num-work-bdr-radius-topr-state": "0px",
>      "--leftg-bottom-left-border-radius": "0px",
>      "--leftg-bottom-left-border-radius-hovered": "0px",
>      "--leftg-bottom-right-border-radius": "0px",
>      "--leftg-bottom-right-border-radius-hovered": "0px",
>      "--leftg-top-left-border-radius": "0px",
>      "--leftg-top-left-border-radius-hovered": "0px",
>      "--leftg-top-right-border-radius": "0px",
>      "--leftg-top-right-border-radius-hovered": "0px",
>      "--module-bottom-left-border-radius": "0px",
>      "--module-bottom-left-border-radius-hovered": "0px",
>      "--module-bottom-right-border-radius": "0px",
>      "--module-bottom-right-border-radius-hovered": "0px",
>      "--module-top-left-border-radius": "0px",
>      "--module-top-left-border-radius-hovered": "0px",
>      "--module-top-right-border-radius": "0px",
>      "--module-top-right-border-radius-hovered": "0px",
>      "--rightg-bottom-left-border-radius": "0px",
>      "--rightg-bottom-left-border-radius-hovered": "0px",
>      "--rightg-bottom-right-border-radius": "0px",
>      "--rightg-bottom-right-border-radius-hovered": "0px",
>      "--rightg-top-left-border-radius": "0px",
>      "--rightg-top-left-border-radius-hovered": "0px",
>      "--rightg-top-right-border-radius": "0px",
>      "--rightg-top-right-border-radius-hovered": "0px"
>    }
> ```
> </details>

 

♦ **Mainland**

<img width="986" height="22" alt="d" src="https://github.com/user-attachments/assets/a949d9e3-5693-4bda-9ad1-1d8d94cc84a0" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>    "@k-ivy/kivy-custom-ftbr": {
>      "--ftbr-bottom-left-border-radius": "0px",
>      "--ftbr-bottom-left-border-radius-hovered": "0px",
>      "--ftbr-bottom-right-border-radius": "0px",
>      "--ftbr-bottom-right-border-radius-hovered": "0px",
>      "--ftbr-distance-bottom": "0px",
>      "--ftbr-distance-top": "0px",
>      "--ftbr-force-mtbr-bdr-bg-bla": "0px",
>      "--ftbr-force-mtbr-bdr-bg-bra": "0px",
>      "--ftbr-force-mtbr-bdr-bg-tla": "0px",
>      "--ftbr-force-mtbr-bdr-bg-tra": "0px",
>      "--ftbr-toolbar-base-width-str": "100%",
>      "--ftbr-toolbar-distance-maximized-bottoma": "0px",
>      "--ftbr-toolbar-distance-maximized-topa": "0px",
>      "--ftbr-toolbar-state-width-stra": "100%",
>      "--ftbr-top-left-border-radius": "0px",
>      "--ftbr-top-left-border-radius-hovered": "0px",
>      "--ftbr-top-right-border-radius": "0px",
>      "--ftbr-top-right-border-radius-hovered": "0px"
>    }
> ```
> </details>


♦ **Mainland - No Rounding**

<img width="986" height="22" alt="c" src="https://github.com/user-attachments/assets/71c7ac4d-2fff-4fd0-8ac8-0b85fa9035e8" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>    "@k-ivy/kivy-custom-ftbr": {
>      "--active-name-num-work-bdr-radius-botl": "0px",
>      "--active-name-num-work-bdr-radius-botl-state": "0px",
>      "--active-name-num-work-bdr-radius-botr": "0px",
>      "--active-name-num-work-bdr-radius-botr-state": "0px",
>      "--active-name-num-work-bdr-radius-topl": "0px",
>      "--active-name-num-work-bdr-radius-topl-state": "0px",
>      "--active-name-num-work-bdr-radius-topr": "0px",
>      "--active-name-num-work-bdr-radius-topr-state": "0px",
>      "--centerg-bottom-left-border-radius": "0px",
>      "--centerg-bottom-left-border-radius-hovered": "0px",
>      "--centerg-bottom-right-border-radius": "0px",
>      "--centerg-bottom-right-border-radius-hovered": "0px",
>      "--centerg-graphic-radius-subcorr": "0px",
>      "--centerg-top-left-border-radius": "0px",
>      "--centerg-top-left-border-radius-hovered": "0px",
>      "--centerg-top-right-border-radius": "0px",
>      "--centerg-top-right-border-radius-hovered": "0px",
>      "--dotted-basel-bdr-radius-botl": "0px",
>      "--dotted-basel-bdr-radius-botl-state": "0px",
>      "--dotted-basel-bdr-radius-botr": "0px",
>      "--dotted-basel-bdr-radius-botr-state": "0px",
>      "--dotted-basel-bdr-radius-topl": "0px",
>      "--dotted-basel-bdr-radius-topl-state": "0px",
>      "--dotted-basel-bdr-radius-topr": "0px",
>      "--dotted-basel-bdr-radius-topr-state": "0px",
>      "--dotted-elem-active-rounding": "0px",
>      "--dotted-elem-active-rounding-state": "0px",
>      "--dotted-elem-inactive-rounding": "0px",
>      "--dotted-elem-inactive-rounding-state": "0px",
>      "--ftbr-bottom-left-border-radius": "0px",
>      "--ftbr-bottom-left-border-radius-hovered": "0px",
>      "--ftbr-bottom-right-border-radius": "0px",
>      "--ftbr-bottom-right-border-radius-hovered": "0px",
>      "--ftbr-distance-bottom": "0px",
>      "--ftbr-distance-top": "0px",
>      "--ftbr-force-mtbr-bdr-bg-bla": "0px",
>      "--ftbr-force-mtbr-bdr-bg-bra": "0px",
>      "--ftbr-force-mtbr-bdr-bg-tla": "0px",
>      "--ftbr-force-mtbr-bdr-bg-tra": "0px",
>      "--ftbr-force-mtbr-bdr-center-bla": "0px",
>      "--ftbr-force-mtbr-bdr-center-bra": "0px",
>      "--ftbr-force-mtbr-bdr-center-tla": "0px",
>      "--ftbr-force-mtbr-bdr-center-tra": "0px",
>      "--ftbr-force-mtbr-bdr-left-bla": "0px",
>      "--ftbr-force-mtbr-bdr-left-bra": "0px",
>      "--ftbr-force-mtbr-bdr-left-tla": "0px",
>      "--ftbr-force-mtbr-bdr-left-tra": "0px",
>      "--ftbr-force-mtbr-bdr-right-bla": "0px",
>      "--ftbr-force-mtbr-bdr-right-bra": "0px",
>      "--ftbr-force-mtbr-bdr-right-tla": "0px",
>      "--ftbr-force-mtbr-bdr-right-tra": "0px",
>      "--ftbr-toolbar-base-width-str": "100%",
>      "--ftbr-toolbar-distance-maximized-bottoma": "0px",
>      "--ftbr-toolbar-distance-maximized-topa": "0px",
>      "--ftbr-toolbar-state-width-stra": "100%",
>      "--ftbr-toolbar-userhome-pfp-rounding": "0px",
>      "--ftbr-top-left-border-radius": "0px",
>      "--ftbr-top-left-border-radius-hovered": "0px",
>      "--ftbr-top-right-border-radius": "0px",
>      "--ftbr-top-right-border-radius-hovered": "0px",
>      "--inactive-name-num-work-bdr-radius-botl": "0px",
>      "--inactive-name-num-work-bdr-radius-botl-state": "0px",
>      "--inactive-name-num-work-bdr-radius-botr": "0px",
>      "--inactive-name-num-work-bdr-radius-botr-state": "0px",
>      "--inactive-name-num-work-bdr-radius-topl": "0px",
>      "--inactive-name-num-work-bdr-radius-topl-state": "0px",
>      "--inactive-name-num-work-bdr-radius-topr": "0px",
>      "--inactive-name-num-work-bdr-radius-topr-state": "0px",
>      "--leftg-bottom-left-border-radius": "0px",
>      "--leftg-bottom-left-border-radius-hovered": "0px",
>      "--leftg-bottom-right-border-radius": "0px",
>      "--leftg-bottom-right-border-radius-hovered": "0px",
>      "--leftg-top-left-border-radius": "0px",
>      "--leftg-top-left-border-radius-hovered": "0px",
>      "--leftg-top-right-border-radius": "0px",
>      "--leftg-top-right-border-radius-hovered": "0px",
>      "--module-bottom-left-border-radius": "0px",
>      "--module-bottom-left-border-radius-hovered": "0px",
>      "--module-bottom-right-border-radius": "0px",
>      "--module-bottom-right-border-radius-hovered": "0px",
>      "--module-top-left-border-radius": "0px",
>      "--module-top-left-border-radius-hovered": "0px",
>      "--module-top-right-border-radius": "0px",
>      "--module-top-right-border-radius-hovered": "0px",
>      "--rightg-bottom-left-border-radius": "0px",
>      "--rightg-bottom-left-border-radius-hovered": "0px",
>      "--rightg-bottom-right-border-radius": "0px",
>      "--rightg-bottom-right-border-radius-hovered": "0px",
>      "--rightg-top-left-border-radius": "0px",
>      "--rightg-top-left-border-radius-hovered": "0px",
>      "--rightg-top-right-border-radius": "0px",
>      "--rightg-top-right-border-radius-hovered": "0px"
>    }
> ```
> </details>

 

♦ **Bubbles**

<img width="986" height="22" alt="e" src="https://github.com/user-attachments/assets/861bf96c-14f6-4364-b74b-ebd093fc9582" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>    "@k-ivy/kivy-custom-ftbr": {
>      "--dotted-basel-bdr-color-bot": "#363636",
>      "--dotted-basel-bdr-color-bot-state": "#333333",
>      "--dotted-basel-bdr-color-left": "#363636",
>      "--dotted-basel-bdr-color-left-state": "#333333",
>      "--dotted-basel-bdr-color-right": "#363636",
>      "--dotted-basel-bdr-color-right-state": "#333333",
>      "--dotted-basel-bdr-color-top": "#363636",
>      "--dotted-basel-bdr-color-top-state": "#333333",
>      "--ftbr-background-color": "#22222200",
>      "--ftbr-background-color-hover": "#00000000",
>      "--ftbr-border-thickness": "0px",
>      "--ftbr-bottom-border-color": "#29292900",
>      "--ftbr-bottom-left-border-radius": "0px",
>      "--ftbr-bottom-left-border-radius-hovered": "0px",
>      "--ftbr-bottom-right-border-radius": "0px",
>      "--ftbr-bottom-right-border-radius-hovered": "0px",
>      "--ftbr-left-border-color": "#29292900",
>      "--ftbr-module-bottom-border-color": "#363636",
>      "--ftbr-module-left-border-color": "#363636",
>      "--ftbr-module-right-border-color": "#363636",
>      "--ftbr-module-top-border-color": "#363636",
>      "--ftbr-right-border-color": "#29292900",
>      "--ftbr-top-border-color": "#29292900",
>      "--ftbr-top-left-border-radius": "0px",
>      "--ftbr-top-left-border-radius-hovered": "0px",
>      "--ftbr-top-right-border-radius": "0px",
>      "--ftbr-top-right-border-radius-hovered": "0px",
>      "--toolbar-hovered-bottom-border-color": "#31323300",
>      "--toolbar-hovered-left-border-color": "#31323300",
>      "--toolbar-hovered-right-border-color": "#31323300",
>      "--toolbar-hovered-top-border-color": "#31323300",
>      "--toolbar-module-hovered-bottom-border-color": "#333333",
>      "--toolbar-module-hovered-left-border-color": "#333333",
>      "--toolbar-module-hovered-right-border-color": "#333333",
>      "--toolbar-module-hovered-top-border-color": "#333333"
>    }
> ```
> </details>

♦ **Bubbles - No Rounding**

<img width="986" height="22" alt="f" src="https://github.com/user-attachments/assets/96fe3600-4f73-4128-bbfa-45b162eb5f9f" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>    "@k-ivy/kivy-custom-ftbr": {
>      "--active-name-num-work-bdr-radius-botl": "0px",
>      "--active-name-num-work-bdr-radius-botl-state": "0px",
>      "--active-name-num-work-bdr-radius-botr": "0px",
>      "--active-name-num-work-bdr-radius-botr-state": "0px",
>      "--active-name-num-work-bdr-radius-topl": "0px",
>      "--active-name-num-work-bdr-radius-topl-state": "0px",
>      "--active-name-num-work-bdr-radius-topr": "0px",
>      "--active-name-num-work-bdr-radius-topr-state": "0px",
>      "--dotted-basel-bdr-color-bot": "#363636",
>      "--dotted-basel-bdr-color-bot-state": "#333333",
>      "--dotted-basel-bdr-color-left": "#363636",
>      "--dotted-basel-bdr-color-left-state": "#333333",
>      "--dotted-basel-bdr-color-right": "#363636",
>      "--dotted-basel-bdr-color-right-state": "#333333",
>      "--dotted-basel-bdr-color-top": "#363636",
>      "--dotted-basel-bdr-color-top-state": "#333333",
>      "--dotted-basel-bdr-radius-botl": "0px",
>      "--dotted-basel-bdr-radius-botl-state": "0px",
>      "--dotted-basel-bdr-radius-botr": "0px",
>      "--dotted-basel-bdr-radius-botr-state": "0px",
>      "--dotted-basel-bdr-radius-topl": "0px",
>      "--dotted-basel-bdr-radius-topl-state": "0px",
>      "--dotted-basel-bdr-radius-topr": "0px",
>      "--dotted-basel-bdr-radius-topr-state": "0px",
>      "--dotted-elem-active-rounding": "0px",
>      "--dotted-elem-active-rounding-state": "0px",
>      "--dotted-elem-inactive-rounding": "0px",
>      "--dotted-elem-inactive-rounding-state": "0px",
>      "--ftbr-background-color": "#22222200",
>      "--ftbr-background-color-hover": "#00000000",
>      "--ftbr-border-thickness": "0px",
>      "--ftbr-bottom-border-color": "#29292900",
>      "--ftbr-bottom-left-border-radius": "0px",
>      "--ftbr-bottom-left-border-radius-hovered": "0px",
>      "--ftbr-bottom-right-border-radius": "0px",
>      "--ftbr-bottom-right-border-radius-hovered": "0px",
>      "--ftbr-left-border-color": "#29292900",
>      "--ftbr-module-bottom-border-color": "#363636",
>      "--ftbr-module-left-border-color": "#363636",
>      "--ftbr-module-right-border-color": "#363636",
>      "--ftbr-module-top-border-color": "#363636",
>      "--ftbr-right-border-color": "#29292900",
>      "--ftbr-toolbar-userhome-pfp-border-thickness": "0px",
>      "--ftbr-toolbar-userhome-pfp-rounding": "0px",
>      "--ftbr-top-border-color": "#29292900",
>      "--ftbr-top-left-border-radius": "0px",
>      "--ftbr-top-left-border-radius-hovered": "0px",
>      "--ftbr-top-right-border-radius": "0px",
>      "--ftbr-top-right-border-radius-hovered": "0px",
>      "--inactive-name-num-work-bdr-radius-botl": "0px",
>      "--inactive-name-num-work-bdr-radius-botl-state": "0px",
>      "--inactive-name-num-work-bdr-radius-botr": "0px",
>      "--inactive-name-num-work-bdr-radius-botr-state": "0px",
>      "--inactive-name-num-work-bdr-radius-topl": "0px",
>      "--inactive-name-num-work-bdr-radius-topl-state": "0px",
>      "--inactive-name-num-work-bdr-radius-topr": "0px",
>      "--inactive-name-num-work-bdr-radius-topr-state": "0px",
>      "--module-bottom-left-border-radius": "0px",
>      "--module-bottom-left-border-radius-hovered": "0px",
>      "--module-bottom-right-border-radius": "0px",
>      "--module-bottom-right-border-radius-hovered": "0px",
>      "--module-top-left-border-radius": "0px",
>      "--module-top-left-border-radius-hovered": "0px",
>      "--module-top-right-border-radius": "0px",
>      "--module-top-right-border-radius-hovered": "0px",
>      "--toolbar-hovered-bottom-border-color": "#31323300",
>      "--toolbar-hovered-left-border-color": "#31323300",
>      "--toolbar-hovered-right-border-color": "#31323300",
>      "--toolbar-hovered-top-border-color": "#31323300",
>      "--toolbar-module-hovered-bottom-border-color": "#333333",
>      "--toolbar-module-hovered-left-border-color": "#333333",
>      "--toolbar-module-hovered-right-border-color": "#333333",
>      "--toolbar-module-hovered-top-border-color": "#333333"
>    }
> ```
> </details>




---

♦ **Islands**

<img width="1600" height="46" alt="bv" src="https://github.com/user-attachments/assets/29e21aed-a284-440d-844a-1d6e96a078c9" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>     "@k-ivy/kivy-custom-ftbr": {
>       "--leftg-hovered-bottom-border-color": "#313233",
>       "--centerg-background-color": "#222222e6",
>       "--rightg-top-border-color": "#292929",
>       "--centerg-hovered-right-border-color": "#313233",
>       "--ftbr-background-color": "#22222200",
>       "--leftg-background-color": "#222222e6",
>       "--toolbar-hovered-left-border-color": "#31323300",
>       "--toolbar-main-hovered-box-shadow": "0px 0px 0px 0px",
>       "--rightg-background-color": "#222222e6",
>       "--rightg-bottom-border-color": "#292929",
>       "--rightg-left-border-color": "#292929",
>       "--centerg-right-border-color": "#292929",
>       "--centerg-hovered-left-border-color": "#313233",
>       "--ftbr-right-border-color": "#29292900",
>       "--leftg-top-border-color": "#292929",
>       "--ftbr-bottom-border-color": "#29292900",
>       "--ftbr-top-border-color": "#29292900",
>       "--leftg-left-border-color": "#292929",
>       "--rightg-hovered-left-border-color": "#313233",
>       "--rightg-hovered-top-border-color": "#313233",
>       "--rightg-right-border-color": "#292929",
>       "--centerg-top-border-color": "#292929",
>       "--toolbar-hovered-bottom-border-color": "#31323300",
>       "--leftg-hovered-left-border-color": "#313233",
>       "--centerg-background-color-hover": "#222222e6",
>       "--ftbr-left-border-color": "#29292900",
>       "--toolbar-main-box-shadow-color": "#2f3a5900",
>       "--rightg-background-color-hover": "#222222e6",
>       "--ftbr-border-thickness": "2px",
>       "--toolbar-main-outer-box-shadow": "0px 0px 0px 0px",
>       "--leftg-hovered-top-border-color": "#313233",
>       "--toolbar-hovered-top-border-color": "#31323300",
>       "--toolbar-main-hovered-bshadow-color": "#2f3a5900",
>       "--rightg-hovered-bottom-border-color": "#313233",
>       "--rightg-hovered-right-border-color": "#313233",
>       "--leftg-hovered-right-border-color": "#313233",
>       "--centerg-hovered-top-border-color": "#313233",
>       "--centerg-left-border-color": "#292929",
>       "--ftbr-background-color-hover": "#22222200",
>       "--centerg-hovered-bottom-border-color": "#313233",
>       "--leftg-bottom-border-color": "#292929",
>       "--leftg-background-color-hover": "#222222e6",
>       "--leftg-right-border-color": "#292929",
>       "--centerg-bottom-border-color": "#292929",
>       "--toolbar-hovered-right-border-color": "#31323300"
>     },
> ```
> </details>

---

♦ **Small Islands**

<img width="1600" height="46" alt="smv" src="https://github.com/user-attachments/assets/53d3a9a7-c7a1-4253-b503-23e1aa193237" />

> <details>
> <summary>Expand for Preset</summary>
> 
> ```yaml
>     "@k-ivy/kivy-custom-ftbr": {
>       "--centerg-hovered-left-border-color": "#313233",
>       "--toolbar-main-hovered-box-shadow": "0px 0px 0px 0px",
>       "--toolbar-hovered-left-border-color": "#31323300",
>       "--centerg-background-color": "#222222e6",
>       "--ftbr-group-max-content": "max-content",
>       "--ftbr-module-clickable-bg-color": "#3a3a3b00",
>       "--leftg-left-border-color": "#292929",
>       "--ftbr-left-border-color": "#29292900",
>       "--rightg-hovered-top-border-color": "#313233",
>       "--rightg-background-color": "#222222e6",
>       "--toolbar-module-hovered-left-border-color": "#36363600",
>       "--ftbr-border-thickness": "2px",
>       "--toolbar-hovered-right-border-color": "#31323300",
>       "--ftbr-module-unclickable-bg-color-hovered": "#3e3d3d00",
>       "--rightg-hovered-left-border-color": "#313233",
>       "--toolbar-main-hovered-bshadow-color": "#2f3a5900",
>       "--rightg-right-border-color": "#292929",
>       "--ftbr-module-right-border-color": "#2e2e2e00",
>       "--toolbar-module-hovered-bottom-border-color": "#36363600",
>       "--toolbar-module-hovered-top-border-color": "#36363600",
>       "--ftbr-module-clickable-bg-color-hovered": "#3e3d3d00",
>       "--centerg-background-color-hover": "#222222e6",
>       "--ftbr-module-unclickable-bg-color": "#3a3a3b00",
>       "--ftbr-top-border-color": "#29292900",
>       "--centerg-hovered-bottom-border-color": "#313233",
>       "--ftbr-background-color-hover": "#22222200",
>       "--centerg-right-border-color": "#292929",
>       "--centerg-bottom-border-color": "#292929",
>       "--ftbr-module-bottom-border-color": "#2e2e2e00",
>       "--ftbr-module-left-border-color": "#2e2e2e00",
>       "--rightg-background-color-hover": "#222222e6",
>       "--centerg-hovered-right-border-color": "#313233",
>       "--centerg-left-border-color": "#292929",
>       "--leftg-background-color": "#222222e6",
>       "--leftg-hovered-right-border-color": "#313233",
>       "--ftbr-right-border-color": "#29292900",
>       "--toolbar-module-hovered-right-border-color": "#36363600",
>       "--ftbr-bottom-border-color": "#29292900",
>       "--toolbar-main-box-shadow-color": "#2f3a5900",
>       "--rightg-hovered-right-border-color": "#313233",
>       "--toolbar-hovered-top-border-color": "#31323300",
>       "--rightg-hovered-bottom-border-color": "#313233",
>       "--toolbar-main-outer-box-shadow": "0px 0px 0px 0px",
>       "--centerg-hovered-top-border-color": "#313233",
>       "--centerg-top-border-color": "#292929",
>       "--ftbr-background-color": "#22222200",
>       "--leftg-hovered-left-border-color": "#313233",
>       "--leftg-right-border-color": "#292929",
>       "--leftg-top-border-color": "#292929",
>       "--rightg-top-border-color": "#292929",
>       "--ftbr-module-top-border-color": "#2e2e2e00",
>       "--leftg-hovered-top-border-color": "#313233",
>       "--leftg-background-color-hover": "#222222e6",
>       "--ftbr-module-clickable-bg-color-focused": "#4b4a4a00",
>       "--leftg-bottom-border-color": "#292929",
>       "--leftg-hovered-bottom-border-color": "#313233",
>       "--rightg-bottom-border-color": "#292929",
>       "--toolbar-hovered-bottom-border-color": "#31323300",
>       "--rightg-left-border-color": "#292929"
>     },
> ```
> </details>

### If you would like to contribute presets, just let me know via discord or github issue!
