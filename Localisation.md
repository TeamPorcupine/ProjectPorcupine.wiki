#Localisation

For helping translator, here is a list of current translation with PR number so we can see if they are up to date.


Language | Translated |  NOT Translated (robot)| PR number and acceptation
------------ | ------------- |------------- |------------- |
English | X | | #239 yes |
German | X | | #146 yes |
Spanish | X | | #166 yes |
Italian | X | | #233 yes |
Kurdish | X | | #241 yes |
Finnish | X | | #183 yes |
French | X | | #262 yes |
Polish | X | | #288 yes |
Swedish | X | | #198 yes |
European Portuguese | X | | #196 no |
Czech | X | | #179 yes |
Afrikaans | | X | #285 yes |
Arabic | | X | #285 yes |
Bosnian (Latin) | | X | #285 yes |
Bulgarian | | X | #285 yes |
Catalan | | X | #285 yes |
Chinese Simplified | | X | #285 yes |
Chinese Traditional | | X | #285 yes |
Cantonese | | X | #285 yes |
Croatian | | X | #285 yes |
Czech | | X | #285 yes |
Danish | | X | #285 yes |
Dutch | X | | #398 yes |
Estonian | | X | #285 yes |
Greek | | X | #285 yes |
Haitian Creole | | X | #285 yes |
Hebrew | | X | #285 yes |
Hindi | | X | #285 yes |
Hmong Daw | | X | #285 yes |
Hungarian | | X | #285 yes |
Indonesian | | X | #285 yes |
Japanese | | X | #285 yes |
Kiswahili | | X | #285 yes |
Korean | | X | #285 yes |
Latvian | | X | #285 yes |
Lithuanian | | X | #285 yes |
Malay | | X | #285 yes |
Maltese | | X | #285 yes |
Yucatec Maya | | X | #285 yes |
Norwegian Bokmål | | X | #285 yes |
Querétaro Otomi | | X | #285 yes |
Persian | | X | #285 yes |
Portuguese | | X | #285 yes |
Romanian | | X | #285 yes |
Russian | X | | #583 yes |
Serbian (Cyrillic) | | X | #285 yes |
Serbian (Latin) | | X | #285 yes |
Slovak | | X | #285 yes |
Slovenian | | X | #285 yes |
Thai | | X | #285 yes |
Turkish | X |  | #337 yes |

#Using the Localization System
There are 2 ways to use the localization system:

**1)** Add a TextLocalizer to the text you want to localize.

**2)** Localize via LocalizationTable.GetLocalized(...)

The details on how to use them:

## 1) TextLocalizer
The TextLocalizer script does the localization stuff for you. It suits most cases. Simply add the script to a UI Text. Then, the text's text should be the key that should be searched for (**key**=Value). The TextLocalizer will localize automatically in the Start() method (if toggled on, defaults to true) or every time the language gets changed. The property _formatValues_ is an array that contains every value that will be formatted.

For example, the array has a length 1, containing **World**. The value for the localization key is **Hello {0}**. The endresult will be: **Hello World**.

This array can be changed at any given time, but after changing it the user should manually call TextLocalizer::UpdateText(...). A better way is to call the method without changing the _formatValues_ array, because it takes a params string[] formatValues. You can immediately push your new array into that method, since it will update the array automatically.

The UpdateText(...) method has a second version, UpdateTextCustom(...). This will also take a string text, which will automatically change the localization key along with the formatValues.

## 2) LocalizationTable.GetLocalized(...)
This is the manual, sometimes better way of localizing stuff. How it works:

Every time you want to localize some text, you call LocalizationTable.GetLocalized(...). This will return the localized version of the input string or, if the key doesn't exist, either the key itself or the localized version of the text in the default version, right now this is _en_US_, based on the Fallback Mode (which is right now ReturnDefaultLanguage).

Some code demonstrating the GetLocalized(...) method:

`string key = "hello_world"; //Assuming this key exists, in this case, it doesn't`

`string[] formatValues = new string[] {"world"}; //Assuming the value contains a single "{0}"`

`string localized = LocalizationTable.GetLocalized(key, formatValues); //This returns the localized string.`

**Keep in mind that all the localization classes are in the namespace _ProjectPorcupine.Localization_.**
