# **About Localization Files**

Terraria's localizations are stored in .json that are modifiable with any text editor. There are multiple files with different categories for each language.

![Unpacked localization files](https://i.imgur.com/ZK5rSxP.png)

## File Format
Localization files are formatted as seen below. Translations are referenced in game by looking up `"Category.Entry"`. The ordering of entries and categories within translation files is irrelevant. If a localization file has a syntax error in it then it may not load thus reducing Terraria's texts to their ID names.

```json
{
    "CategoryName": {
        "EntryName": "Resulting Translation",
        "AnotherEntry": "More Translations"
    },
    "AnotherCategory": {
        "EntryName": "Entry names can be the same as entry names in other categories."
    }
}
```

## Special Formatting
Some translations have special formatting that requires texts be inserted in a position dependent on the grammar of the language. Others rely on the name of another defined translation for use within the translation.

```json
{
    "GameUI": {
        "DPS": "{0} damage per second",
        "UIScale": "UI Scale: {0}% ({1}%)"
    },
    "CommonItemTooltip": {
        "FlightAndSlowfall": "Allows flight and slow fall",
        "RightClickToOpen": "<right> to open",
        "MinorStats": "Minor improvements to all stats"
    },
    "ItemTooltip": {
        "Hoverboard": "{$CommonItemTooltip.FlightAndSlowfall}\nHold DOWN and JUMP to hover",
        "Present": "{$CommonItemTooltip.RightClickToOpen}",
        "FestiveWings": "{$CommonItemTooltip.FlightAndSlowfall}",
        "ChristmasPudding": "{$CommonItemTooltip.MinorStats}"
    }
}
```

`{0}`, `{1}`, `{2}` Are used to format translations by inserting text at the specified position. The numbering is the ordering of the parameters when formatting the text. So in `"{0}ft {1}in"`, `{0}` will always be feet and `{1}` will always be inches no matter which order the `{#}`'s appear in.

`{$Category.Entry}` Is used to reference another translation within the translation. Normal text can still exist in a translation when another translation is referenced.

## Escape Characters
Escape characters are used to insert characters that would normally interrupt the formatting of the file. Each code below can be used to insert the specified character.

Code|Result
:--|:--
`\'`|Single Quote `'`
`\"`|Double Quote `"`
`\\`|Backslash `\`
`\n`|New Line
`\r`|Carriage Return
`\t`|Tab

        