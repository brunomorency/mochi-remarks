# Remarks for [Mochi Cards](https://mochi.cards)
CSS styles to add remarks into [Mochi Cards](https://mochi.cards) content. 

## How to install
1. From the [Mochi](https://mochi.cards) app, go in the _Appearance_ tab in the settings. 
1. There's a _Custom CSS Theme_ section at the bottom, click _Add theme_ and select the css file with the theme and language titles you want to use

## How to use
In your card content, you can now add any of the following blocks:
```html
<note>
  This will appear as a note
</note>
<tip>
  This will appear as a tip
</tip>
<hint>
  This will appear as a hint
</hint>
<example>
  This will appear as an example
</example>
<important>
  This will appear as something important
</important>
<warning>
  This will appear as a warning
</warning>
<caution>
  This will appear as something to be cautious about
</caution>
```
If you don't like these custom tags, you can also use the following format:
```html
<div class="note">
  This will appear as a note
</div>
<div class="tip">
  This will appear as a tip
</div>
<div class="hint">
  This will appear as a hint
</div>
<div class="example">
  This will appear as an example
</div>
<div class="important">
  This will appear as something important
</div>
<div class="warning">
  This will appear as a warning
</div>
<div class="caution">
  This will appear as something to be cautious about
</div>
```

In a rendered card, they'll look like this :

> [!TIP]
> I'm using the French style sheet, use the English one if you want inserted titles in English

![mochi-remarks-rendered](mochi-remarks-rendered.png)

## Contributing
Feel free to contribute a translation of titles by copying the style into a new CSS file and chaning the titles at the top.
