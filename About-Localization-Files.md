# **About Localization Files**

Terraria's localizations are stored in .json that are modifiable with any text editor. There are multiple files with different categories for each language.

## File Format
Localization files are formatted as seen below. Translations are referenced in game by looking up `"Category.Entry"`. If a localization file has a syntax error in it then it may not load thus reducing Terraria's texts to their ID names.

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
Some translations have special formatting that requires texts be injected in, in a position dependent on the grammar of the language. Others rely on the name of another defined translation for use within the translation.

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

`{0}`, `{1}`, `{2}` Are used to format translations by injecting text.

`{$Category.Entry}` Is used to reference another translation within the translation. Normal text can still exist in an translation when another translation is referenced.

## Escape Characters

Code|Result
:--|:--
`\'`|Single Quote `'`
`\"`|Double Quote `"`
`\\`|Backslash `\`
`\n`|New Line
`\r`|Carriage Return
`\t`|Tab

        