# Design Tokens

How I name design tokens, and which words I use for them. [`tokens.json`](tokens.json) is the set to start a project from: all the names, none of the values.

## The principle

A token name says what the token is for, never what its value is or how strong it is.

| Instead of | Use | Because |
| --- | --- | --- |
| `Color.Red` | `Color.Intent.Negative` | The red can change, the meaning does not. |
| `Motion.Fast` | `Motion.Duration.Feedback` | "Fast" does not tell you when to use it. |
| `Spacing.S` | `Spacing.Between.Related` | A size only tells you the order, not the reason. |

A name that describes the purpose answers the question you have while building: which one do I pick here?

## Anatomy of a name

```
Category.Group.Name
```

- **Category** is the kind of property: `Color`, `Typography`, `Spacing`, `Shape`, `Elevation`, `Motion`.
- **Group** is one vocabulary within that category. It only exists when a category has more than one: `Color` has four, `Spacing` has two. `Shape` and `Elevation` have one each, so they have none. `Motion` is the exception: `Duration` is its only vocabulary so far, and it is a group already.
- **Name** is the purpose.

Names are written in PascalCase. In CSS the path becomes a custom property in kebab-case:

```
Color.Brand.Accent  ->  --color-brand-accent
```

## The words

Every group uses one kind of word, so the names within a group can be compared with each other.

| Group | Kind of word |
| --- | --- |
| `Color.Brand` | Role in the brand identity |
| `Color.Surface` | Layer in the stacking order |
| `Color.Text` | Role of the text |
| `Color.Intent` | Message being conveyed |
| `Typography.Typeface` | What the typeface is made for |
| `Typography.Size` | Rank in the reading hierarchy |
| `Spacing.Between` | How closely two things belong together |
| `Spacing.Within` | Kind of thing the space is inside |
| `Shape` | Kind of thing being rounded |
| `Elevation` | Layer in the stacking order |
| `Motion.Duration` | Reason the motion exists |

Some words return in more than one category and mean the same thing each time. `Control` and `Surface` are kinds of thing, in `Spacing.Within` and in `Shape`. `Raised` and `Overlay` are layers, in `Color.Surface` and in `Elevation`.

### Color

| Token | Use it for |
| --- | --- |
| `Color.Brand.Primary` | The main brand color. |
| `Color.Brand.Secondary` | The second brand color. |
| `Color.Brand.Accent` | Making something stand out. |
| `Color.Surface.Canvas` | The background of the page. |
| `Color.Surface.Base` | The default surface, such as a section. |
| `Color.Surface.Raised` | A surface that sits above the base, such as a card. |
| `Color.Surface.Overlay` | A floating surface, such as a dialog or a menu. |
| `Color.Text.Default` | Body text and headings. |
| `Color.Text.Supporting` | Captions, help text and metadata. |
| `Color.Intent.Negative` | An error, or a destructive action. |
| `Color.Intent.Positive` | Something that succeeded. |
| `Color.Intent.Cautionary` | Something that needs attention. |
| `Color.Intent.Informative` | A neutral message. |

`Color.Brand` is the exception to the principle: `Primary` and `Secondary` rank the brand colors instead of saying what they are for.

### Typography

| Token | Use it for |
| --- | --- |
| `Typography.Typeface.Display` | Large, short text such as headings. |
| `Typography.Typeface.Text` | Long-form reading. |
| `Typography.Size.Caption` | Text that supports something else, such as a caption. |
| `Typography.Size.Body` | Running text. |
| `Typography.Size.Subheading` | A heading within a section. |
| `Typography.Size.Heading` | The heading of a section. |
| `Typography.Size.Title` | The title of a page. |

`Display` and `Text` are common typographic terms, for a typeface made for large sizes and one made for reading. Using them keeps the typeface names apart from the size names.

The size names describe the typical use, not the only one. A large number in a statistic may well use `Typography.Size.Title` without being a title.

### Spacing

`Between` is the space between two things, from smallest to largest:

| Token | Use it between |
| --- | --- |
| `Spacing.Between.Joined` | Parts of a single element, such as an icon and its label. |
| `Spacing.Between.Related` | Elements that belong directly together, such as a label and its field. |
| `Spacing.Between.Grouped` | Elements within the same group, such as the fields of a form. |
| `Spacing.Between.Separate` | Groups that stand on their own. |
| `Spacing.Between.Distinct` | Parts of a page that have nothing to do with each other. |

`Within` is the space inside one thing:

| Token | Use it inside |
| --- | --- |
| `Spacing.Within.Control` | A button or a form field. |
| `Spacing.Within.Surface` | A card, a dialog or a menu. |
| `Spacing.Within.Section` | A full-width band of a page, above and below its content. |
| `Spacing.Within.Page` | The page itself, as its side margin. |

Each `Within` token is a single length. A control usually needs more space at its sides than above and below, and how to express that is still an open question.

### Shape

The corner radius of a thing:

| Token | Use it for |
| --- | --- |
| `Shape.Control` | Buttons and form fields. |
| `Shape.Surface` | Cards, dialogs and menus. |

### Elevation

The shadow that lifts a surface off the one below it:

| Token | Use it for |
| --- | --- |
| `Elevation.Raised` | A surface that sits above the base, such as a card. |
| `Elevation.Overlay` | A floating surface, such as a dialog or a menu. |

### Motion

From shortest to longest:

| Token | Use it for |
| --- | --- |
| `Motion.Duration.Feedback` | A response to direct input, such as hover or press. |
| `Motion.Duration.Transition` | An element changing state, such as a menu opening. |
| `Motion.Duration.Emphasis` | Motion that is meant to draw attention. |

## Adding a token

- **Within an existing group**, use the same kind of word as the names that are already there.
- **A new group** only when a category gets a second vocabulary. Adding easing to `Motion` is one, a third duration is not.
- **A new category** only for a new kind of property.
- **Refer to an existing token** instead of repeating its value, by putting its path between braces in `$value`: `"$value": "{Color.Brand.Primary}"`.
- **If the only name you can find is a size or a strength**, it is probably not a token. See below.

## What is deliberately not a token

- **Opacity.** It is almost always a way to derive a color, and then the meaning belongs to that color: supporting text is a text color, not text at 75%.
- **Hover and active colors.** "Slightly darker on hover" is one rule for every color, not a decision per color. Derive it in CSS, for example with `color-mix()`.
- **Scales.** How a project arrives at its sizes, with a fluid scale or by hand, is not part of the naming.

## The file

`tokens.json` follows the shape of the Design Tokens Community Group format: every token has a `$type` and a `$value`.

The values are placeholders, written the way CSS specifications write value types: `<color>`, `<length>`, `<shadow>`, `<time>`, `<family-name>`. That makes the file a template and not a working token file: it is meant to be copied, not to be read by tooling.

To use it, copy the file into a project and fill in the values.

Filling in CSS values such as `#ff0000` is enough to use the names in CSS. It does not make the file valid for the format: there a color, for example, is an object and not a string. See the [specification](https://www.designtokens.org/tr/2025.10/format/) when the file has to be read by tooling.
