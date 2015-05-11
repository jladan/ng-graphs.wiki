
Quickstart
==========

The built library (and typescript declarations) are available [on github](https://github.com/jladan/bower-ng-graphs), and can be installed with Bower via

    bower install https://github.com/jladan/bower-ng-graphs.git

No, we're not registered in the bower repository yet. 

The `d3.js` and `angular.js` scripts need to be included on the page before `graphs.js`. They are available through bower, npm, source, and on content delivery networks (CDN).

Then, you're ready to use it in the page. All directives are in the `ngGraphs` angular module, which should be included in your angular app. A default theme is provided in `plot-style.css`.

All plots go on a set of axes. The `axes` directive controls the scales and renders the horizontal and vertical axes. For example:

    <html>
    <head>
    <script src='lib/angular/angular.js'></script>
    <script src='lib/d3/d3.js'></script>
    <script src='lib/ng-graphs/ng-graphs.js'></script>
    <link rel="stylesheet" href="lib/ng-graphs/plot-styles.css" />
    </head>
    <body ng-app="ngGraphs">
    <div axes options="{xDomain: [-6,6]}" style="height:400px;">
        <plot data="[[-6,-1], [0,1], [6,-4]]" options="{}"></plot>
        <line start="[-6,0]" end="[6,0]" options="{strokeWidth:1, color:'black'}"></line>
    </div>
    </body>
    </html>

Each element inside the `axes` directive is rendered in the same space, using the coordinate system of the axes. Thus, that line draws a horizontal rule for y=0. The `options` and `data` attributes (and `start` and `end`) are standard AngularJS scope variables. That is, any variables in the parent controller's scope or javascript expressions (as supported by Angular) can be used.

A much more involved demo can be seen in [`demo/`](https://github.com/jladan/ng-graphs/tree/master/demo). In the demo, an Angular controller is used to create data and provide configurations for several different graphs rendered on the page.

Types of Graph(ic)s
-------------------

The following graphs and graphical elements are included (full details in [api reference](./api-reference)):

### `plot`

Plot a series of data or a trail. The `data` argument is expected to have the type `Array<[number,number]>` (using Typescript conventions). Options can set stroke width, colour, etc.

### `function`

Exactly Like the plot, except taking a javascript function (type `(x: number) => number`) defined in the scope as `f` instead of a data series.

### `histogram`

Draw a histogram. Here, `data` is an `Array<number>`. The data is put into bins based on the `xDomain` option (of either `axes` or `histogram`) and `bins` option (of the `histogram`).

### `line`

Draw a line from `start` to `end`. The coordinates are the the coordinate system set up by `axes`, of type `[number, number]`.