# Styling Integral UI Components

## Philosophy

Integral UI offers no opinions when it comes to the look and feel of the components.
Our primary concern is the _behaviour_ of the components.

Most of the time this means you have complete control over theming the style of these components. 
However, sometimes a style declaration is required to allow the component to function. For example,
the `<int-overlay>` component tail/arrow implementation requires a 1px border surrounding the entire 
content. An implementer can only set that border color, they cannot remove it or change its width).

## CSS custom properties

The primary way to style the look and feel of any Integral UI component is through CSS custom properties 
(CSS variables). Each component offers a different set of style hooks, exposed as CSS custom properties
that start with the component name. For example: to style the `<int-tooltip>` background you write a rule 
in your stylesheet such as:

```CSS
/* All <int-tooltip> elements will have a yellow background */
int-tooltip {
    --int-tooltip-background: #FFCC00
}
```