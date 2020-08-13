> **NOTE:** The preferences referenced in this document do not exist on Firefox 79 or higher.

If your selected scrollbar width is not being applied to any pages in Firefox, scrollbar width customization may be disabled in your browser. To enable this feature, follow these steps:

1. Type `about:config` in the Firefox address bar to open the [Firefox Configuration Editor](https://support.mozilla.org/kb/about-config-editor-firefox).
2. Bypass the security warning, if necessary.
3. Find the `layout.css.scrollbar-width.enabled` preference.
4. Double-click it or use the toggle button to change its value to `true`.
5. Restart Firefox.

When Firefox restarts, the extension should now be able to adjust the width of your scrollbars on most pages.

> **NOTE:** Some pages cannot be customized by this browser extension. For more information, please review [Pages this extension cannot modify](https://github.com/WesleyBranton/Custom-Scrollbar/wiki/Pages-this-extension-cannot-modify).