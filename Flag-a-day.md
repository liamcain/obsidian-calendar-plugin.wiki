## How to add the snippet

Create a file called `calendar-starred.css` inside the [[Snippets]] folder of your vault.

Add the following:

```css
#calendar-container [data-tags~="flagged"] {
  color: var(--text-error); /* Make the text red */
}
```