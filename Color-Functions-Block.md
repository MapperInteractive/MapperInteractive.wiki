## Configuration

This block displays two dropdowns for user to apply color functions on the graph.
  
- A colormap list, builtin, can't be modified currently.
- A function list, function generate the value for the color map, provide by user.

A function list entry is an object of two keys: 'name' and 'func'. For example,
 
```
{
  name: "Size",
  attr: "size"
}
```

Given a node, the above function will return the value of `node["size"]`.

In some cases, the needed value is not store on the node directly.
You can change the `func` to a JavaScript function. 

For example, a node has two attributes "height" and "width".
We want to use the maximum value of "height" and "width" as the color function value.

```
{
  name: "Max Dimension",
  func: function(node) { return Math.max(node["height"], node["width"]); }
}
```

## Full example:

We have nodes in format of

```
{
  "node": 1,
  "height": 10,
  "width": 25,
  "depth": 16
}
```

We first create a block instance

```
let block = require("blocks/ColorFunctions");
let config = {
    "values": [
      {
        name: "Max Dimension",
        func: function(node) { return Math.max(node["height"], node["width"]); }
      },
      {
        name: "Depth",
        attr: "depth"
      }
    ]
}
```

 
let config = {
   "functions"
 }