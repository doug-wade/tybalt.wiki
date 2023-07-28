## Background

One of the most common uses for contexts is to have a theme

```js
import { createContext } from '@tybalt/core';

export const theme = createContext('theme', {
    primaryColor: 'rebeccapurple',
    secondaryColor: 'bisque',
    fontFamily: 'Consolas',
    linkColor: '#ffcc99',
});
```

For instance, you could have a light theme and a dark theme that you toggle between, or a website theme that varies from user to user. In a closed-dom web component systems, since other solutions (like css classes and variables) can't reach the shadow dom, so contexts are the only way to communicate the theme data between components.

The trouble comes when you need to compose a css style block. We take a render function for css

```js
defineComponent({
  css({ theme }) {
    return `
      background-color: ${primaryColor};
      font-family: ${fontFamily};
    `
  },
  contexts: { theme }
})
```

But as I note [here](https://github.com/doug-wade/tybalt/blob/master/packages/core/src/api/define-component.ts#L216), we probably don't want to be in the business of recommending that users re-render styles regularly because it leads to excessive thrash. Instead what we can do is add an extra block to the computed html returned by the web component that has a set of css 

```html
<style>
  var(--my-background-color): ${theme.primaryColor};
  var(--my-font-family): ${theme.fontFamily};
</style>
<style>
  .my-class {
    font-family: --my-font-family;
    background-color: --my-background-color;
    color: white;
  }
</style>
<div>
  <p class="my-class">My Themed Component</p>
</div>
```

## Option 1: Coerce all keys on the reserved keyword "theme" to css variables

### Cons

- I don't really want to be in the business of having reserved keys in the return value of the setup function
- I'd prefer to be able to merge multiple observable values to get a single stylesheet

## Option 2: Supply an option

```js
defineComponent({
  contextsToCssVariables: [pageTheme, userTheme, lightOrDarkTheme],
  contexts: { pageTheme, userTheme, lightOrDarkTheme }
})
```

The order specified by array is the precedence -- the items later in the list overwrite the items earlier in the list.

### Cons

- why not re-render the generated styles from other observables from the render function?

## Option 3: Add all keys from render function as css variables

```js
/**
*  Produces:
*
*  :root {
*    var(--theme-dark-blue): #1bd;
*    var(--custom-class-name): #2ce;
*  } 
*
*/
defineComponent({
  contexts: { theme },
  render: ({ customColor }) {
    return { customColor: cssCase(customColor) };
  }
})
```

### Cons

- you have to prefix the css variable with the object name
- high odds of collisions, given the large number of css variables generated

## Option 4: Add a different option

```js
// Note that the values passed as props and the contexts are added to the style
// 
defineComponent({
  contexts: { userTheme, pageTheme },
  props: { exampleProp: required() },
  renderKeysToCssVariables: ['exampleProp', 'userTheme'],
})
```

### Cons

- Magic strings 
- Requires you to add an option for best performance in the default case

## Option 5: Return a different shaped object from render

### Cons

- Requires us to reserve return values from the render method

## Open Questions

If I wanted to remove an option from a theme object, how would I do that?