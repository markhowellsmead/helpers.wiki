## Ajax
* [News plugin content via AJAX](https://gist.github.com/markhowellsmead/98de3dbaaec2faf52e0863907b5e403e)

## Command Line Interface (CLI)
* [What TYPO3 offers and how to add custom CLI tasks](https://usetypo3.com/typo3-and-cli.html)

## Content element start and end time
TYPO3 6.2 (and perhaps 7?) don't usually allow you to set a start or end time for a content element in a language other than ``sys_language_uid=0``. To get around this, add the following lines to the *ext_tables.php* file of the template extension.

````
unset($GLOBALS['TCA']['tt_content']['columns']['starttime']['l10n_display']);
unset($GLOBALS['TCA']['tt_content']['columns']['starttime']['l10n_mode']);
unset($GLOBALS['TCA']['tt_content']['columns']['endtime']['l10n_display']);
unset($GLOBALS['TCA']['tt_content']['columns']['endtime']['l10n_mode']);
````

## Content Element Wizard
Adds a plugin directly to the content element wizard, instead of requiring the editor to choose “General plugin” and then the specific plugin.

* Add the following code to TSConfig.
* `Form` relates to the plugin name. (Fluid template.)

````
mod.wizards.newContentElement.wizardItems.plugins {
    elements {
        my_extension {
            icon = ../typo3conf/ext/my_extension/Resources/Public/Icons/Form.gif
            title = LLL:EXT:frp_browsercheck/Resources/Private/Language/locallang_be.xlf:my_extension_form.title
            description = LLL:EXT:my_extension/Resources/Private/Language/locallang_be.xlf:my_extension_form.description
            tt_content_defValues {
                CType = list
                list_type = my_extension_form
            }
        }
    }
}
````

## ExtBase
### Localization/Translation
````
namespace Frappant\FrpBrowsercheck\Controller;
use TYPO3\CMS\Extbase\Utility\LocalizationUtility;
…
echo LocalizationUtility::translate('mailsubject', 'FrpBrowsercheck');
````

### var_dump
    \TYPO3\CMS\Extbase\Utility\DebuggerUtility::var_dump($var);

## REST API
* [ext:rest](https://rest.cundd.net/) by Daniel Corn. Also at [Github](https://github.com/cundd/rest). Slack-like support/chat at [Gitter](https://gitter.im/cundd/rest).