`axes` Directive
================

The `axes` directive is the main drawing area element. It creates an SVG element with an internal coordinate system based on the scales, and draws a set of horizontal and vertical axes. We recommend adding it to an element with an attribute.

Options
-------
The directive reads one attribute defined variable: `options`. The options should be an object with the following members:


| Memeber | Type | Default | Effect |
|---------|------|---------|--------|
|xDomain  | `[number, number]` | undefined | Sets a fixed domain for the horizontal axis (autoscale if undefined) |
|yDomain  | `[number, number]` | undefined | Sets a fixed domain for the vertical axis (autoscale if undefined) |
|xScale  | `'log'` or `'linear'` | `'linear'` | The type of scale to use for the horizontal axis (always uses linear with invalid setting) |
|yScale  | `'log'` or `'linear'` | `'linear'` | The type of scale to use for the vertical axis (always uses linear with invalid setting) |
|xLabel  | `string` | `''` | Label for the horizontal axis |
|yLabel  | `string` | `''` | Label for the horizontal axis |
|padding  | `[top, left, bottom, right]` | `[30,30,30,30]` | Space around the drawing area. Axes and labels are drawn in this space. |

### Notes about autoscaling the domain

When the `xDomain` or `yDomain` options are not set, the axes controller tries to determine the values based on contents. The following procedure is used:

    if xDomain is undefined
        ask each child element for its preferred x-domain
        set xDomain to the smallest interval covering all domains preferred by child elements
        if xDomain is empty, set xDomain to [0,1]

    if yDomain is undefined
        ask each child element for its preferred y-domain (based on xDomain)
        set yDomain to the smallest interval covering all domains preferred by child elements
        if yDomain is empty, set yDomain to [0,1]

It is necessary to go in this order, because some types of graph (histogram and function) require a defined xDomain to calculate their data.

### Note about Log-scale

The logarithm is undefined for negative numbers (outside of complex analysis). Rather than fail, a warning is omitted, and the lower bound of the interval is changed to `1e-6`. If this makes the interval invalid (upper bound less than lower bound), then the upper bound is changed to `1`.



Theme
-----
The appearance of the axes can be controlled with CSS. The full hierarchy for the rendered components is

    [axes] > svg > g.axis > text.label
                          > path
                          > g.tick > line
                                   > text

for the label, rule (axis line itself), tickmark, and tick label (value) respectively.

Recommended selectors for themes are:

    .axis .label
    .axis .path
    .axis .tick line
    .axis .tick text