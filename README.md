# Meteor AutoForm Hint
Add hints to your quickForms, defined via  SimpleSchema. Compatible with bootstrap3 and bootstrap5.
Ready for Meteor 3 and AutoForm 7+

[![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active)
![GitHub](https://img.shields.io/github/license/jankapunkt/meteor-autoform-hint.svg)


## Installation

```
meteor add jkuester:autoform-hint
```

If you want to use bootstrap add the following package:

```
meteor add communitypackages:autoform-bootstrap5
```

This will auto-override the rendering method of `afFormGroup_bootstrap5` template. 
The template will keep all it's original functionality. Works also with bootstrap5.

### Usage

Define a hint on your schema:

```javascript
new SimpleSchema({
  username: {
    type: String,
    autoform: {
      hint: 'Enter a username. Allowed characters are....'
    }
  },
  password: {
    type: String,
    autoform: {
      hint: 'Enter a password. Allowed characters are....'
    }
  }
})
```

### Customization


Note, that the default position is on top next to the label. You can also define the position more precise using `hintTop` and `hintBottom`:

```javascript
new SimpleSchema({
  username: {
    type: String,
    autoform: {
      hintTop: 'Enter a username. Allowed characters are....'
    }
  },
  password: {
    type: String,
    autoform: {
      hintBottom: 'Enter a password. Allowed characters are....'
    }
  }
})
```

You can also customize the position / style by defining the following css classes:

```css
.afhint-bottom-block {
  /* style here */
}

.afhint-top-block {
  /* style here */
}
```

### License

MIT, 2026 Jan Küster
