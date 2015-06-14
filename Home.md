Welcome to the listgroup.js wiki!

For examples and usage see http://rickardn.github.io/listgroup.js/

# JavaScript API

## Usage
Enable list group via JavaScript:

    $('#example').listgroup(options)

### Options

    click

| Name | Type | Default | Description
|:------|:------|:---------|:---------------
| animation | boolean | true | Apply a CSS fade transition to the popover
| click     | function | '' | If a function is given, it will be called with its `this` reference set to the list group item element that was clicked.