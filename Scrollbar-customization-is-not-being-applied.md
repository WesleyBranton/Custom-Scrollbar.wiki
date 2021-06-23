> **NOTE:** This help page only applies to Firefox users.

Firefox includes a hidden setting that may override the Custom Scrollbars settings in some cases. If you are having issues with the scrollbar width and/or color not being changed by the add-on, please try the following:

1. Enter `about:config` into the address bar to open Firefox's advanced configuration screen.
2. Bypass the warning screen, if it appears. The setting we are changing does not impact privacy or security.
3. Type `widget.non-native-theme.enabled` into the search bar that appears on that page.
4. Double click the preference or press the toggle button to change its value to `false`.
5. Close all Firefox windows.

Once you have closed all Firefox windows, the issue should go away when you open Firefox.

## Don't see the preference?
If the preference does not show on the list, make sure that you have the "Show only modified preferences" checkbox unchecked. Having this checkbox enabled may prevent the preference from appearing on the list because you have not previously edited it.

If the preference still does not show on your list, you should see an option to create the a new preference. To do this, make sure that "Boolean" is selected as the type of preference and press the "Add" button. You may need to double click the preference or press the toggle button after creating the preference to set the value to `false`.