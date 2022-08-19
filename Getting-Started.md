## Getting Started

To get started using the IMGUIGML_UI wrapper it is super simple. Follow these steps to get up and running in no time.

### Installation from Market Place

1. fill in
1. See below after Installation

### Installation from Github

1. Download `.yymps` file found in the [release tab](https://github.com/GamemakerCasts/imguigml_ui/releases).
1. In your project using the `tools` menu click on `Import Local Package`
1. Navigate to where you saved the `.yymps` file and click "Open"
1. Add both the Included Files and Plugins folder and click "Import".
1. See below after Installation

### After Installation

Once you have installed the files you will want to create a new instance of `"ui"` on the object you want to control your UI. To do so you will need to initialize the class

```
ui = new UI();
ui.init();
```