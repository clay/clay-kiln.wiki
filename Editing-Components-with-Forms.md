The main way people interact with components is through forms. These allow you to edit single fields, groups of fields, and component settings in a consistent and manageable way. The simplest possible form is a single field in the schema:

```yaml
title:
  _has: text
```

And a corresponding `data-editable` attribute in the template:

```handlebars
<span data-editable="title">{{ title }}</span>
```

When someone clicks on the title, a form will open with a single text input, allowing them to edit it.

## Behaviors

Each field in a form is composed of "behaviors": Small, self-contained templates with styles and logic that can be combined together. [Kiln has many built-in behaviors](https://github.com/clay/clay-kiln/blob/master/behaviors/README.md), and custom behaviors can be added [through the API](https://github.com/clay/clay-kiln/wiki/Kiln-APIs#behaviors).

To add behaviors to a field, list them in the order they should display in the UI:

```yaml
title:
  _has:
    - label
    - required
    -
      fn: description
      value: A concise description of this field
    -
      fn: wysiwyg
      type: single-line
      buttons:
        - bold
        - italic
```

As you can see, Kiln provides some syntactical sugar to make writing behaviors easier. They can be specified as strings, objects, or arrays of objects, depending on how complex your field is.

```yaml
# if you have a single behavior with no arguments, you can simply use a string
hasOneBehaviorWithNoArguments:
  _has: text

# if you have a single behavior but it has arguments, use an object
hasOneBehaviorWithArguments:
  _has:
    fn: text # fn points to the behavior, e.g. behaviors/text.js
    required: true

# if you have multiple behaviors, use an array
hasMultipleBehaviors:
  _has:
    - label
    - text

# you can mix and match strings (behaviors without arguments) and objects (behaviors with arguments) in your arrays
hasMultipleBehaviorsWithArguments:
  _has:
    - label
    - required
    -
      fn: description
      value: Write stuff here
    -
      fn: text
      type: url
```

## Field Label

By default, field labels (in forms, validation messages, and other places) will use the name of the field. You may specify a different label by adding `_label` to a field:

```yaml
title:
  _label: Post Title
  _has:
    - label
    - text
```

The `label` behavior (and any other place where the field name would display) will now use "Post Title" instead of simply "Title".

## Display

There are three ways Kiln displays forms, governed by the `_display` property: `inline`, `overlay`, and `settings`. Besides allowing different functionality, certain displays are better for editing certain types of content.

**Inline** means that the form will replace the content inline. It is best when there's a 1:1 match between how your content looks and how it's edited. Some examples:

* clicking into a paragraph should display a `wysiwyg` text editor inline
* clicking into a header should allow you to edit that header (a single `text` field) in place
* clicking on an image should allow you to change that image

![](http://up.keats.me/251C233B0e0c/Screen%20Shot%202017-06-26%20at%202.12.35%20PM.png)

**Overlay** is the default way forms display, and means they'll open up in an overlay pane when clicked. It's best when there's a 1:many match between how your content looks and how it's edited. Some examples:

* an article headline displays a single line of text, but when editing you want to specify long, short, social, and seo headlines
* links look like a single line of text, but when editing need a url and title

![](http://up.keats.me/2v233G311M1L/Screen%20Shot%202017-06-26%20at%202.13.05%20PM.png)

**Settings** is a special kind of overlay form that's best when there's a many:many match between how your content looks and how it's edited. Some examples:

* a social share component allows you to enable or disable a large number of social media services
* an article has metadata that's never displayed, but is used to generate feeds and gets sent to analytics
* a feed component specifies the exact elasticsearch query it uses to populate items

![](http://up.keats.me/0h3h0I2a0Y3E/Screen%20Shot%202017-06-26%20at%202.13.32%20PM.png)

### Settings

While settings forms look similar to overlay forms, they don't correspond to a `data-editable` attribute that people can click. Instead, added a settings form will show a gear icon in the component selector, allowing the end user to access it.

![](http://up.keats.me/0k083K3E3V1y/Screen%20Shot%202017-06-26%20at%202.08.42%20PM.png)

### Tabbed Form Sections

Overlay and settings forms may also use _tabbed sections_. Specify them in the fields property of your group by wrapping the section name in parenthesis (similar to how you specify site-specific components in a component list)

```yaml
_groups:
  settings:
    fields:
      - alt
      - imageLink
      - creditOverride
      - slideshowJSONPath (Slideshow)
      - slideshowButtonText (Slideshow)
      - slideshowType (Slideshow)
      - sass (Custom Styles)
```

If you specify sections for some fields but leave the other fields blank, they'll be added to a "General" section. Fields and sections will appear in the form in the order they've been listed.

![](http://up.keats.me/2T052M1f413O/Screen%20Shot%202017-06-26%20at%202.16.03%20PM.png)