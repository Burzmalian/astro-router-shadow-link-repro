# `<ClientRouter />` misses links clicked through another shadow root

`<ClientRouter />` looks for the clicked link with `event.composedPath()[0].closest('a, area')`.
`closest()` cannot leave a shadow root, so the link is not found when the click starts in the
shadow root of an element inside the link. The browser then does a full page load.

## Steps

1. `npm install`
2. `npm run dev`
3. Click each of the four links and watch "Document loaded at".

## Result

| Link | Markup | Result |
| --- | --- | --- |
| 1 | `<a>text</a>` | time stays the same |
| 2 | `<a><x-label>text</x-label></a>` | time changes: full page load |
| 3 | `<x-link><x-label>text</x-label></x-link>` | time changes: full page load |
| 4 | `<x-link>text</x-link>` | time stays the same |

`x-label` renders `<slot>` in an open shadow root. `x-link` renders `<a href><slot></slot></a>`
in an open shadow root.

## Expected

All four links navigate client-side. The link is in `event.composedPath()` in every case.
