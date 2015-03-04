## Introduction

Here a simple HTML example to show which files have to be loaded to get a network graph running with the shipped sample data:

    <!DOCTYPE html>
    <html>

    <head>
      <meta charset="utf-8">
      <title>D3 Force APEX Plugin</title>
      <script src="./lib/x2js/xml2json-modified-1.1.5.min.js"></script>
      <script src="./lib/d3/d3-3.5.3.min.js"></script>
      <link href="./css/d3-force-1.0.0.css" rel="stylesheet" type="text/css">
      <script src="./js/d3-force-1.0.0.min.js"></script>
    </head>

    <body
      onload="example = net_gobrechts_d3_force().debug(true).start();">
    </body>

    </html>

A you can see, you have to initialize a variable with the d3 force function before you can interact with the graph:

    var example = net_gobrechts_d3_force.start();
 
In the example above the graph is directly started with the start method. You can use method chaining to configure the chart and interact with it:

    var example = net_gobrechts_d3_force('domContainerToAppendTheGraph', 
                                         {"width":"700","height":"500"})
      .onNodeClickFunction(function(data,event){
        console.log(data,event,this);
        })
      .debug(true)
      .start();

In the example above also you see two parameters to initialize the graph - both are optional. The first one is the DOM container where the graph should be appended. If this container is not existing in the DOM, then the container is created under the body element. The second parameter is a configuration object. You can use the customize wizard to get your configuration object. This wizard has a predefined set of values, e.g. you can choose values between 300 and 1200 for the width. If this does not meet your requirements, you can of course change these values in your configuration object. If you do so and use the customize wizard later on, your additional values are appended to the select lists of the wizard.

There are two ways to start the wizard. If the graph is in debug mode there is a link "Customize Me" rendered in the graph. The other way is to directly start the wizard by setting the customize option to true:

    example.customize(true).start();


## Method Overview

* [start](#start)
* [showBorder](#showborder)
* [showSelfLinks](#showselflinks)
* [showLinkDirection](#showlinkdirection)
* [showTooltips](#showtooltips)
* [tooltipPosition](#tooltipposition)
* [colorScheme](#colorscheme)
* [labelsCircular](#labelscircular)
* [dragMode](#dragmode)
* [pinMode](#pinmode)
* [nodeEventToStopPinMode](#nodeeventtostoppinmode)
* [onNodeContextmenuPreventDefault](#onnodecontextmenupreventdefault)
* [nodeEventToOpenLink](#nodeeventtoopenlink)
* [nodeLinkTarget](#nodelinktarget)
* [autoRefresh](#autorefresh)
* [refreshInterval](#refreshinterval)
* [useDomParentWidth](#usedomparentwidth)
* [width](#width)
* [height](#height)
* [minNodeRadius](#minnoderadius)
* [maxNodeRadius](#maxnoderadius)
* [labelDistance](#labeldistance)
* [selfLinkDistance](#selflinkdistance)
* [linkDistance](#linkdistance)
* [charge](#charge)
* [gravity](#gravity)
* [chargeDistance](#chargedistance)
* [linkStrength](#linkstrength)
* [friction](#friction)
* [theta](#theta)
* [positions](#positions)
* [onNodeMouseenterFunction](#onnodemouseenterfunction)
* [onNodeMouseleaveFunction](#onnodemouseleavefunction)
* [onNodeClickFunction](#onnodeclickfunction)
* [onNodeDblclickFunction](#onnodedblclickfunction)
* [onNodeContextmenuFunction](#onnodecontextmenufunction)
* [sampleData](#sampledata)
* [customize](#customize)
* [debug](#debug)
* [inspect](#inspect)
* [version](#version)


## start()

This method starts the graph and terminates the method chain. You can configure your graph with all the available methods, but without the start method your changes will NOT take effect. You can pass new data to the start method as a string containing JSON or XML data. If you use the APEX plugin, then the start method internally does the AJAX call to your Oracle database, but you can prevent this behavior by passing a data string to this method. This also means, that you can use data from a textarea or a report for the APEX plugin, to overwrite the existing data and you dont need to configure any query to run this plugin. If you do so and you do not pass data to the start method on the very first call, then the plugin provides sample data - it is the same data with the [APEX online demo] (https://apex.oracle.com/pls/apex/f?p=18290) of this plugin, there is no query configured and you get therefor the sampledata :-)

## showBorder()

Boolean. If true, a class named border is added to the SVG element, if false the class will be removed. It depends on you to change the css for this class. In the default the border will be "1px solid silver" with a border radius of 5px.

## showSelfLinks()

Boolean. If true, then links with the same source and target are rendered along a path around the node bottom.

## showLinkDirection()

Boolean. If true, you get an marker at the end of a link.

## showTooltips()

Boolean. If true and you provided in your source data an attribute INFOSTRING, then a tooltip is shown by hovering a node.

## tooltipPosition()

Can be "node", "svgTopLeft" or "svgTopRight".

## colorScheme()

Can be "color20", "color20b", "color20c", "color10" or "direct".  The first four use the color functions provided by D3, which return up to 20 colors for the given keywords for your data attribute COLORVALUE - this can be a text like a department name or a postal zip code. With the last option you can provide direct css color values in your data like blue or #123456.

## labelsCircular()

Boolean. If true, then the labels are rendered along a path around the nodes. You can overwrite this attribute on node level by setting a attribute called LABELCIRCULAR on the node to true or false. As an example you can see this in the online demo on the node named KING.

Attention: If you set the LABELCIRCULAR attribute a specific or all nodes, then the global configuration parameter labelsCircular has no effect on these nodes and is also not changeable in the customize wizard.

## dragMode()

Boolean. If true, the nodes are draggable.

## pinMode()

Boolean. If true, the nodes are fixed (pinned) at the end of a drag event.

## nodeEventToStopPinMode()

String. Can be "none", "click", "dblclick" and "contextmenu" and defines, which event will release a node. This releasing of a node is sometimes a bit unstable (not on the code side, but on the visualizing side) and depends on the next tick event. You have to play around with this. If you want only all nodes to be released you can simply set the pin mode to false and start the graph.

## onNodeContextmenuPreventDefault()

Boolean. If true, the context menu default browser action on the nodes are prevented. This could be useful, if you want to implement an own context menu for the nodes.

## nodeEventToOpenLink()

String. Can be "none", "click", "dblclick" or "contextmenu". Works only for nodes, who have a filled LINK attribute.

## nodeLinkTarget()

String. This text is used as the link target, when a node has a LINK attribute. 

There are two special keywords: "none" and "nodeID". If you use "none", the link is opened in the same window/tab where your graph is currently shown. If you use "nodeID", the ID of the currently clicked node is used as the target attribute, this means - you get one window/tab for each node in your graph - when you click a second time on the same node, the window/tab is reused. 

Anything else is not interpreted - your given text is simply used as the target attribute of the link. This is also the case for the third option in the customize wizard called "_blank". If you use this, then each click on a node opens in a new window/tab. You are not restricted to use only the predefined select options. It is up to you to overwrite the value in your configuration object. As an example: If you want to have always the same window/tab for each click on a node, then simply provide a text here, that is fit your needs e.g. "myOwnWindowName".

## autoRefresh()

Boolean. If true, the graph is refreshed automatically. This makes only sense when running as APEX plugin - here you have the SQL queries for loading new data with AJAX. If you run your code standalone, you have to provide new data as parameter in the start method and therefore you have to use your own auto refresh logic.

## refreshInterval()

Numeric. The refresh interval in milliseconds.

## useDomParentWidth()

Boolean. If true, the width of the chart(SVG element) is aligned to its DOM parent element.

## width()

Numeric. The width of the chart.

## height()

Numeric. The height of the chart.

## minNodeRadius()
 
Numeric. The minimum node radius. Each node radius is calculated by its SIZEVALUE attribute in a range between the minimum and the maximum node radius.
 
## maxNodeRadius()

Numeric. The maximum node radius. Each node radius is calculated by its SIZEVALUE attribute in a range between the minimum and the maximum node radius.

## labelDistance()

Numeric. The distance of a label from the nodes outer border.

## selfLinkDistance()

Numeric. The distance of the self link path around a node.

## linkDistance()

Numeric. The distance between nodes centers.

## charge()

Numeric. Gets or sets the charge strength to the specified value. For more informations have a look at the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#charge).

## gravity()

Numeric. Gets or sets the gravitational strength to the specified numerical value. For more informations see the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#gravity).

## chargeDistance()

Numeric. Gets or sets the maximum distance over which charge forces are applied. For more informations have a look at the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#chargeDistance). This option is not shown in the customize wizard.

## linkStrength()

Numeric. Gets or sets the strength (rigidity) of links to the specified value in the range [0,1]. For more informations see the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#linkStrength).

## friction()

Numeric. Gets or sets the friction coefficient to the specified value. For more informations have a look at the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#friction).

## theta()

Numeric. Gets or sets the Barnes–Hut approximation criterion to the specified value. For more informations see the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#theta).

## positions()

Numeric. Gets or sets the current positions of all nodes. This lets you save and load a specific layout and works nice together with the pin mode.

## onNodeMouseenterFunction()

Function. Gets or sets the function for the mouseenter event.

As the first two parameters you get the event and the node, which was clicked. Here a simple example:

```
function(event, node){
  console.log("this:"); console.log(this);
  console.log("event:"); console.log(event);
  console.log("node:"); console.log(node);
}
``` 

## onNodeMouseleaveFunction()

Function. Gets or sets the function for the mouseleave event. 

As the first two parameters you get the event and the node, which was clicked. Here a simple example:

```
function(event, node){
  console.log("this:"); console.log(this);
  console.log("event:"); console.log(event);
  console.log("node:"); console.log(node);
}
``` 

## onNodeClickFunction()

Function. Gets or sets the function for the click event.

As the first two parameters you get the event and the node, which was clicked. Here a simple example:

```
function(event, node){
  console.log("this:"); console.log(this);
  console.log("event:"); console.log(event);
  console.log("node:"); console.log(node);
}
``` 

## onNodeDblclickFunction()

Function. Gets or sets the function for the dblclick event.

As the first two parameters you get the event and the node, which was clicked. Here a simple example:

```
function(event, node){
  console.log("this:"); console.log(this);
  console.log("event:"); console.log(event);
  console.log("node:"); console.log(node);
}
``` 

## onNodeContextmenuFunction()

Function. Gets or sets the function for the contextmenu event.

As the first two parameters you get the event and the node, which was clicked. Here a simple example:

```
function(event, node){
  console.log("this:"); console.log(this);
  console.log("event:"); console.log(event);
  console.log("node:"); console.log(node);
}
``` 

## sampleData()
Gets or sets the sample data. This makes only sense before the first start, because only on the first start without data available the sample data is used. After the first start you can provide new data with the start method. Example:
    
    //first start
    example.sampleData('<node>...').start();

    //later
    example.start('<node>...');

## customize()

Boolean. Gets or sets the customize status. If enabled, the customizing wizard is opened, otherwise closed.
    
    var example = net_gobrechts_d3_force();
    example.customize(true).start();

## debug() 

Boolean. Gets or sets the debug mode. When debug is enabled, there is a link rendered in the SVG to start the customize wizard and debug messages are written to the console.

## inspect()

Shows the current closure object, which holds all functions, variables and data. This method expects no parameter and terminates the method chain.

## version()

Shows the current plugin version. This method expects no parameter and terminates the method chain.