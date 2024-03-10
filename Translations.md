Brave Frontier Godot supports translations for zone names, zone descriptions, and dialogue. We have complete English translations and partial French translations.

## Requirements
You will need a third-party tool to edit and create `.csv` (comma separated values) files. Any text editor will work, but we suggest using one of the below tools.

- Libre Office Calc
- Microsoft Excel
- Google Sheets

You will also need to know the locale code of the language you want to translate. [Listing of Local Codes](https://docs.godotengine.org/en/stable/tutorials/i18n/locales.html#doc-locales)

## Editing Translations
Translations are stored in the `Assets` folder in each dungeon. We will add a translation to the `Areas/Area/Mistral/AdventurePrairie/Assets/translations.csv`. This is what Godot uses to generate translations for each language. You should see the `translations.en_US.translation` and `translations.fr_FR.translation` files. These are the generated files. These are not edited directly.

Open the CSV file in your preferred editor. The following example shows the .CSV in Libre Calc.

![Import Settings](https://github.com/aMytho/brave-frontier-godot/assets/58316242/ff94c00c-8ab4-4753-93b1-36e728d9e26a)

![CSV Editor](https://github.com/aMytho/brave-frontier-godot/assets/58316242/e789d481-6306-4fb4-9395-6cf0d20445be)

Add a new key. Each key represents a single string. You can use any capitalized name for the key, but we suggest following our formats.

Zone Names: `ZONENAME_TITLE`
Zone Description: `ZONENAME_DESCRIPTION`
Dialogue: `ZONENAME_DIALOGUE_NUMBER`

Next, add the translation for the language. We already have English and French translations. You can add to those or add a new column for a new language. You only have to add the English translation. The others are all optional. Once you added the new strings, save the file.

## Using Translations

Using translations is very easy. Simply add the key to the zone title, zone description, or dialogue  resource you want translated. Godot *should* automatically re-import the translations and generate the new files. If it doesn't, you can do it manually. Select the .csv file in the Godot file browser. Open the import menu and select "Reimport".

If you added a new language, you will need to manually load the language. Open the Project Settings and go to the Localization page. Add the new translation file using the "Add" button.

When you launch the game you can view your new translations! If you are testing a language other than the default OS language, you can switch to it by setting the locale in the `Internationalization/Locale/Test` Project Settings.

If you need help create an issue. Alternatively, read the Godot translation documentation linked below.

https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_translations.html

https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html