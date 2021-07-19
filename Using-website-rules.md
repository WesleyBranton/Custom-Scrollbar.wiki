Website Rules are used to link a Settings Profile to a specific website, allowing you to fully customize your internet browsing experience. When visiting a website that has a Website Rule, the Settings Profile that you have set will be used instead of the default profile.

## Adding Website Rules
When you are on the website that you would like to add a Website Rule for, press the Custom Scrollbars toolbar button. This will show you what Settings Profile is currently being used on that website. You can select the profile that you would like to use on that website and press the Use on this website button.

> **NOTE:** If the toolbar menu does not show the Use on this website button, a Website Rule cannot be applied to that page. See [[Pages this extension cannot modify]] for more information.

Website Rules can also be manually added from the Website Rules tab on the add-on options page. This will list all of the Website Rules that are currently added and you can press the Add button to create a new Website Rule.

On the dialog that appears, enter the Domain that you want the rule to apply to. Do not include any pages or the protocol (for example, `http://`). If you are creating a Website Rule for the subdomains of a website, check the Subdomains Only option (more information in the Subdomain Website Rules section). Finally, select the profile that you want to use on that website and press the Save button.

## Editing Website Rules
Website Rules can be modified using the Custom Scrollbars toolbar button, using the same process described in the previous section.

The Website Rules tab on the add-on options page also allows you to edit rules. To change the Settings Profile linked to a Website Rule, press the Change Profile button next to the rule that you want to change. From the dialog that appears, select the Settings Profile you want to use and press the Save button.

To edit more than one Website Rule at once, use the checkmark next to the domain that you want to edit and press the Change Profile of Selected button located under the search bar. You can then select the profile that you want to use from the drop-down menu and save the changes.

## Removing Website Rules
Website Rules can be removed using the Custom Scrollbars toolbar button. The process is the same as adding a Website Rule, but you can select Use Default from the drop-down menu and then press the Use on this website button.

The Website Rules tab on the add-on options page also allows you to remove rules. To delete a Website Rule, press the Remove button next to the rule that you want to remove.

To remove multiple Website Rules at once, use the checkmark next to the domain that you want to edit and press the Delete Selected button located under the search bar.

## Subdomain Website Rules
Subdomain rules are special Website Rules that apply to any subdomain of a specific website. For example, a subdomain rule for `example.com` would apply to `www.example.com`, `abc.example.com` and `test.example.com`.

These Website Rules can only be created, modified or removed on the Website Rules tab of the add-on options page.

A regular Website Rule overrides a subdomain Website Rule. For example, if Rule A is for `www.example.com` and Rule B is for the subdomains of `example.com`, Rule A will be used if you visit `www.example.com`.

When visiting a website that is included in a subdomain Website Rule, this is indicated by an informational message on the Custom Scrollbars toolbar button menu.