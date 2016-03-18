# Markdown
Assist’s posts are all written using Markdown. You can think of markdown as a shorthand for writing HTML.
If you are not familiar with markdown below is a brief overview of what is commonly used in Assist. If you need more details you can follow the link provided below to learn more.

You can head to [Online Markdown Editor](http://dillinger.io/) while you go through this documentation to practice.

# Headers
Headers from `h1` to `h6` are created with a `#` at each level.

___This:___
```
# Header1
## Header2
### Header3
#### Header4
##### Header5
###### Header6
```

___Will render to:___
# Header1
## Header2
### Header3
#### Header4
##### Header5
###### Header6

# Body Content (Paragraph Text)
Paragraphs are written as normal, plain text and will be wrapped in `<p></p>` tags. A new paragraph is constructed by using 2 carriage returns ('Enter/Return' button).

___This:___

```
This text in this paragraph is just some sample text that will be used as a placeholder to show a paragraph example.[carriage return]
[carriage return]
This text in the second paragraph. This paragraph contains less text than the first.
```

___Will render to:___

This text in this paragraph is just some sample text that will be used as a placeholder to show a paragraph example.

This text in the second paragraph. This paragraph contains less text than the first.

# Links
A basic link in markdown.

___This:___

`[Link Text](http://example.com)`

___Will render to:___

[Link Text](http://example.com)

Because we want our links to be accessible as possible, we add a title to our links whenever possible like so:

___This:___

`[Link Text](http://example.com "Link Title")`

___Will render to:___

[Link Text](http://example.com "Link Title") (Hover over and you'll notice the difference)

# Lists
Most posts in Assist, if not all, require a listing of steps, so learning how to create lists in markdown is very important.

We mainly use __ordered lists__ in Assist.

___This:___

```
1. Item one
2. Item two
3. Item three
```

___Will render to:___

1. Item one
2. Item two
3. Item three

(Simple, right?)

# Images
Images are used throughout Assist. So, the markdown for images is a must know. Images are very similar to links, the difference is that we use a preceding exclamation point. Whenever possible make sure to add Alt and title text.

___This:___

`![Alt text](http://lorempixel.com/400/200/)`

___Will render to:___

![Alt text](http://lorempixel.com/400/200/)

# Conclusion
If you want to explore more details about Markdown, or if you are not finding what you need in this wiki page, you can check out the following markdown documentation.

[Markdown Documentation on GitHub](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet)