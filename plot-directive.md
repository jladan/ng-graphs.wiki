`plot` Directive
================

The `plot` directive is used to display a data series inside a set of [axes](./axes-directive). It converts an array of `[x, y]` pairs to an SVG path.

Options
-------
The directive reads two attributes: `options` and `data`. The `data` attribute should evaluate to an array of `[x,y]` pairs (in typescript: Array<[number, number]>). The options should be an object with the following members:


| Memeber | Type | Default | Effect |
|---------|------|---------|--------|
|color  | `string` | `undefined` | Sets the `stroke` property of the plot's style (the color) |
|strokeWidth  | `number` | `undefined` | Sets the `stroke-width` property of the plot's style |

### Notes about styles

The future plan is to allow an arbitrary set of styles to be set in the options, either in the actual `options` attribute, or by transfering the `style` attribute to the svg element.

Theme
-----
The appearance of the plots can be controlled with CSS as well. The hierarchy is

    [axes] > svg > g[clip-path="url(#plotArea)"] > path.plot

Recommended selectors for themes are `.plot` or `path.plot`.
