flowcharty is a JavaScript library for drawing flowchart. This is depends on D3.js(>=4.0).

## Installing
For npm, `npm install flowcharty`. And when using in an environment that supports ES modules, you can import:
```
import Flowcharty from "flowcharty";
```

You can also use `lib/flowcharty.js` in browser:
```
<script src="https://d3js.org/d3.v5.min.js"></script>
<script src="./lib/flowcharty.js"></script>
```

## Definition
You must define nodes, map and links as JSON. ex: 
```
{
  nodes: [
    {id: 'start', label: {name: 'Start node'}},
    {id: 'step1', label: {name: 'This is first step.'}},
    {id: 'end', label: {name: 'END'}},
  ],
  map: [
    ['start'],
    ['step1'],
    ['end'],
  ],
  links: [
    {source: 'start', target: 'step1'},
    {source: 'step1', target: 'end'}
  ]
}
```

### nodes
`nodes` is array of node data. Node has id, label and style.

#### id (_required_)

`id` is a node identifier. You can use any words, but it must be unique.

#### label
`label` is for a node label text. Besides the `name` attribute, it has properties such as `color` of labels.
* name (**_required_**)
  * Label text string.
  * ex: `name: 'This is first step'`
* dx / dy
  * Relative distance in the x-axis / y-axis direction from the center of the node.
  * default value: `-10`
  * ex: `dx: -20, dy: 10`
* textAnchor
  * Label `name`'s text-anchor.
  * Can be used `start`, `middle` or `end`.
  * default value: `end`
  * ex: `textAnchor: 'middle'`
* color
  * Label `name`'s text color.
  * default value: `#000`
  * ex: `color: 'rgb(241, 136, 8)'`
* fontSize
  * Label `name`'s font size.
  * default value: `12px`
  * ex: `fontSize: '1em'`
* fontFamily
  * Label `name`'s font family.
  * default value: `sans-serif`
  * ex: `fontFamily: 'メイリオ'`

#### style
* shape
  * Node's shape.
  * Can be used `circle`, `rect`, `nothing`.
    * note:
      * `circle` is actually drawn as an `ellipse` elemnt.
      * `nothing` dose not draw any shapes. You can use position for `link`.
  * default value: `circle`
  * ex: `shape: 'rect'`
* width / height
  * Rectangle node's width / height.
  * note:
    * This value is ignored by `circle` shape.
  * default value: `20`
  * ex: `width: 120, height: 50`
* rx / ry
