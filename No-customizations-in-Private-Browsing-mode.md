If your custom scrollbar is not being displayed on any pages in Firefox (like this page for example) when in [Private Browsing](https://support.mozilla.org/kb/private-browsing-use-firefox-without-history), the extension likely doesn't have permission to run while in Private Browsing mode. This is the default behaviour of Firefox, to protect user privacy.

To enable this feature, follow these steps:

1. Type `about:addons` in the Firefox address bar to open the Add-ons Manager.
2. Select the `Custom Scrollbars` extension.
3. Under the `Details` tab, ensure that `Run in Private Windows` option is set to `Allow`.
4. Restart Firefox.

When Firefox restarts, the extension should now be able to adjust your scrollbars on most pages when in Private Browsing mode.

**NOTE:** Some pages cannot be customized by this browser extension. For more information, please review [Pages this extension cannot modify](https://github.com/WesleyBranton/Custom-Scrollbar/wiki/Pages-this-extension-cannot-modify).