# Custom GlotPress Source
Contributors: agencenous, bastho  
Tags: glotpress, translation, localisation, internationalization, premium, custom  
Requires at least: 5.3  
Tested up to: 6.0  
Stable tag: 1.3.1
License: GPLv2  
License URI: https://www.gnu.org/licenses/gpl-2.0.html  

Allows to manage translations from a custom GlotPress install.

## Description

This plugin allows to manage translations from a custom glotpress install in parralel of the main WordPress tranlsation repository.

It is particullary interresting for translating premium themes or plugins.

Downloads can be done manually from the upgrade page.


## Installation

1. Upload to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPress admin
3. You can edit defaults settings in Settings > GlotPress
4. Fill your custom glotpress URL

## Frequently asked questions

### Does the plugin support multisite install?
Yes, but it has to be network actived.
## Changelog

### 1.3.1

- Fix Theme interpretation (Bug introduced in 1.2.2)

### 1.3

- Manage "per project" updates
- Use cache for available translation storage

### 1.2.2

- Cleanup domains

### 1.2.1

- Add filter hook on projects
- Add filter hook on file URL

### 1.2

- Add support for CiviCRM extensions

### 1.1

- Initial release
