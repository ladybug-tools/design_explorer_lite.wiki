# Getting Started

Any study that has been formatted to display on the [Full Design Explorer](https://tt-acm.github.io/DesignExplorer/) can be displayed using Design Explorer Lite. Simply hit the "Get Data" button in the upper right-hand corner of the Design Explorer Lite interface and paste a URL to the location where your CSV and images live.

![Get Data Button](https://github.com/ladybug-tools/design_explorer_lite/raw/master/resources/images/usage/get_data.png)

You can try out a few different sample studies by pasting links to the following Design Explorer Studies:
- Parametric Facade: https://drive.google.com/drive/folders/0Bz2PwDvkjovJNjhxRkg4WXlNMTA
- Parametric THERM Model: https://drive.google.com/drive/folders/1O5myP9lUWT3fS-_cSvvMYi2PlBL5sLkS
- Test Box Energy Model: https://drive.google.com/drive/folders/0Bz2PwDvkjovJWFNVa2RvU1dlMG8


# File Preparation

If you are not familiar with the structure of Design Explorer Data, you should check out the [File Preparation Section of the Full Design Explorer](https://github.com/tt-acm/DesignExplorer/wiki/File-Preparation). There you will find information about how to structure CSVs for use on Design Explorer Lite.

The [Colibri Plugin within TTToolbox](https://www.food4rhino.com/app/tt-toolbox) is also very helpful for formatting parametric studies from Grasshopper correctly.

Lastly, [Mingbo Peng's Tutorials](http://www.mpendesign.com/tutorial/how-to-use-design-explorer/) are very helpful for learning both of the items above.


# The settings_lite.json Structure

While any existing Design Explorer Study can be viewed with Design Explorer Lite, the real magic happens when you customize the Design Explorer Lite content to display your own mix of images, charts and metrics.

To build your own Design Explorer Lite settings, just hit the "Settings" button in the upper right corner of the screen.
![Settings Button](https://github.com/ladybug-tools/design_explorer_lite/raw/master/resources/images/usage/settings.png)

There, you will be able to build up a settings_lite.json file by selecting the visualizations that you would like to create and adding the parameters and variables of your study to these visualizations.

![Settings Menu](https://github.com/ladybug-tools/design_explorer_lite/raw/master/resources/images/usage/settings_menu.png)

Once satisfied with the result, you can hit the "Save" button to download the settings_lite.json file.  If you put this file in the same google drive folder as your data, the next time that you load up the data, you will see your custom visualizations formatted with the options you have chosen.

![Settings Save Button](https://github.com/ladybug-tools/design_explorer_lite/raw/master/resources/images/usage/save_button.png)

[See here for a full list of json properties that can be edited to give you custom visualizations in Design Explorer Lite.](https://github.com/ladybug-tools/design_explorer_lite/wiki/settings_lite.json-Properties)