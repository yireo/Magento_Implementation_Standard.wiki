# Theming

## Basic standards
- Themes should be extending parent themes using a `etc/theme.xml` file.
- Anyone touching the XML layout files should have sufficient knowledge of XML layouts.

## Advanced standards
- Complex XML layout updates should be added by adding a Magento module to the theme that adds its own XML layout file, as to prevent cluttering `local.xml`.
- JavaScript should be written using bare JS, jQuery (Magento 2) or Prototype (Magento 1).