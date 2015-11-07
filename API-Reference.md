* [Introduction](#introduction)
* [Node Attributes](#node-attributes)
* [Link Attributes](#link-attributes)
* [Included Sample Data](#included-sample-data)
    * [XML Notation Example](#xml-notation-example)
    * [JSON Notation Example](#json-notation-example)
* [Example Queries](#example-queries)
* [API Methods](#api-methods)
    * [Command And Helper Methods](#command-and-helper-methods)
        * [start](#start)
        * [render](#render)
        * [resume](#resume)
        * [zoom](#zoom)
        * [zoomSmooth](#zoomsmooth)
        * [transform](#transform)
        * [moveFixedNodes](#movefixednodesxy)
        * [releaseFixedNodes](#releasefixednodes)
        * [positions](#positions)
        * [sampleData](#sampledata)
        * [data](#data)
        * [nodeDataById](#nodedatabyid)
        * [showLoadingIndicator](#showloadingindicator)
        * [domParentWidth](#domparentwidth)
        * [options](#options)
        * [optionsCustomizationWizard](#optionscustomizationwizard)
        * [customize](#customize)
        * [debug](#debug)
        * [inspect](#inspect)
        * [version](#version)
    * [Node Render Options](#node-render-options)
        * [minNodeRadius](#minnoderadius)
        * [maxNodeRadius](#maxnoderadius)
        * [colorScheme](#colorscheme)
        * [dragMode](#dragmode)
        * [pinMode](#pinmode)
        * [nodeEventToStopPinMode](#nodeeventtostoppinmode)
        * [onNodeContextmenuPreventDefault](#onnodecontextmenupreventdefault)
        * [nodeEventToOpenLink](#nodeeventtoopenlink)
        * [nodeLinkTarget](#nodelinktarget)
        * [showLabels](#showlabels)
        * [labelsCircular](#labelscircular)
        * [labelDistance](#labeldistance)
        * [preventLabelOverlappingOnForceEnd](#preventlabeloverlappingonforceend)
        * [labelPlacementIterations](#labelplacementiterations)
        * [showTooltips](#showtooltips)
        * [tooltipPosition](#tooltipposition)
        * [alignFixedNodesToGrid](#alignfixednodestogrid)
        * [gridSize](#gridsize)
    * [Link Render Options](#link-render-options)
        * [linkDistance](#linkdistance)
        * [showLinkDirection](#showlinkdirection)
        * [showSelfLinks](#showselflinks)
        * [selfLinkDistance](#selflinkdistance)
    * [Graph Render Options](#graph-render-options)
        * [useDomParentWidth](#usedomparentwidth)
        * [width](#width)
        * [height](#height)
        * [setDomParentPaddingToZero](#setdomparentpaddingtozero)
        * [showBorder](#showborder)
        * [showLegend](#showlegend)
        * [showLoadingIndicatorOnAjaxCall](#showloadingindicatoronajaxcall)
        * [lassoMode](#lassomode)
        * [zoomMode](#zoommode)
        * [minZoomFactor](#minzoomfactor)
        * [maxZoomFactor](#maxzoomfactor)
        * [autoRefresh](#autorefresh)
        * [refreshInterval](#refreshinterval)
        * [chargeDistance](#chargedistance)
        * [charge](#charge)
        * [gravity](#gravity)
        * [linkStrength](#linkstrength)
        * [friction](#friction)
        * [theta](#theta)
    * [Event Functions](#event-functions)
        * [onNodeMouseenterFunction](#onnodemouseenterfunction)
        * [onNodeMouseleaveFunction](#onnodemouseleavefunction)
        * [onNodeClickFunction](#onnodeclickfunction)
        * [onNodeDblclickFunction](#onnodedblclickfunction)
        * [onNodeContextmenuFunction](#onnodecontextmenufunction)
        * [onLinkClickFunction](#onlinkclickfunction)
        * [onLassoStartFunction](#onlassostartfunction)
        * [onLassoEndFunction](#onlassoendfunction)


## Introduction

Here a simple HTML example to show which files have to be loaded to get a network graph running with the shipped sample data:

    <!DOCTYPE html>
    <html>

    <head>
        <meta charset="utf-8">
        <title>D3 Force APEX Plugin</title>
        <link  href="css/d3-force-2.0.0.css" rel="stylesheet" type="text/css">
        <script src="lib/d3/d3-3.5.6.min.js"></script>
        <script src="js/d3-force-2.0.0.min.js"></script>
    </head>

    <body
        onload="example = netGobrechtsD3Force()
            .debug(true)
            .lassoMode(true)
            .onLassoEndFunction( function(event, data){ console.log('Lasso end triggered - data:', data); } )
            .onLinkClickFunction( function(event, data){ console.log('Link click triggered - data:', data); } )
            .onNodeClickFunction( function(event, data){ console.log('Node click triggered - data:', data); } )
            .zoomMode(true)
            .useDomParentWidth(false) //true can be useful for responsive layouts
            .start();">
    </body>

    </html>

As you can see, you have to initialize a variable with the d3 force function before you can interact with the graph. In the example above you see also

    var example = netGobrechtsD3Force.start(); //shortest possible way to get a graph up and running with the shipped sample data

In the shortest possible example above the graph is directly started with the start method. You can use method chaining to configure the chart and interact with it:

    var example = netGobrechtsD3Force('domContainerToAppendTheGraph',
                                         {"width":"700","height":"500"})
      .onNodeClickFunction( function(event,data){ console.log(event,data,this); } )
      .debug(true)
      .start();

In the example above you see two parameters to initialize the graph - both are optional. The first one is the DOM container where the graph should be appended. If this container is not existing in the DOM, then the container is created under the body element. The second parameter is a configuration object. You can use the customize wizard to get your configuration object. This wizard has a predefined set of values, e.g. you can choose values between 300 and 1200 for the width. If this does not meet your requirements, you can of course change these values in your configuration object. If you do so and use the customize wizard later on, your additional values are appended to the select lists of the wizard.

There are two ways to start the wizard. If the graph is in debug mode there is a link "Customize Me" rendered in the graph. The other way is to directly start the wizard by setting the customize option to true:

    example.customize(true).start(dataObjectOrString);

Each configuration option is also implemented as a get and set method. This means, instead of providing a configuration object you can use method chaining to configure your graph (you can see this in the very first example above). This is also useful to reconfigure your graph after the initial start:

    example.width();             //get the current graph width
    example.width(700).resume(); //set the current graph width and resume the force for centering the graph
    example.width(700).start();  //set the current graph width and (re)start the graph for centering
                                 //resume needs less work in the browser than start, which does all the work on the input data

ATTENTION: Some options/methods are instantly working, some needs a resume of the graph force, some needs a complete render cycle with the start or render method. Please have also a look in the method descriptions for [start](#start), [render](#render), [resume](#resume).


## Node Attributes

Node attributes are case sensitive:

- ID: mandatory, string, alphanumeric node identifier
- SIZEVALUE: mandatory, number, numeric base for radius calculation
- COLORVALUE: mandatory, string, HTML color code or any alphanumeric string - see also [colorScheme](#colorscheme)
- LABEL: optional, string, label for the node
- LABELCIRCULAR: optional, boolean, overwrites the global option [labelsCircular](#labelscircular)
- INFOSTRING: optional, string, this string is shown as a tooltip - see also [showTooltips](#showtooltips) and [tooltipPosition](#tooltipposition)       
- LINK: optional, string, URL to open on configurable event - see also [nodeEventToOpenLink](#nodeeventtoopenlink)
- IMAGE: optional, string, URL to a background image for a node instead of a fill color
- fixed: optional, boolean, pin status of a node
- x: optional, number, x position of fixed (pinned) node
- y: optional, number, y position of fixed (pinned) node

Fixed, x and y are native D3 attributes - they must be lowercase


## Link Attributes

Link attributes are case sensitive:

- FROMID:  mandatory, string, id of node, where a link starts (links are able to showing directions, see also
  [showLinkDirection](#showlinkdirection))
- TOID: mandatory, string, id of node, where a link ends
- STYLE: optional, string, can be `solid` (default), `dotted` or `dashed`
- COLOR: optional, string, must be a HTML color code like `green` or `#00ff00`
- INFOSTRING: optional, string, this string is shown as a tooltip - see also [showTooltips](#showtooltips)
  and [tooltipPosition](#tooltipposition)       


## Included Sample Data

The following data (XML notation) is included in the source code. You can deliver your data in three formats: XML string, JSON string or JavaScript object (JSON).


### XML Notation Example

    <data>
        <nodes ID="7839" LABEL="KING is THE KING, you know?" COLORVALUE="10" COLORLABEL="Accounting" SIZEVALUE="5000"
            LABELCIRCULAR="true" LINK="http://apex.oracle.com/"
            INFOSTRING="This visualization is based on the well known emp table." />
        <nodes ID="7698" LABEL="BLAKE" COLORVALUE="30" COLORLABEL="Sales" SIZEVALUE="2850" />
        <nodes ID="7782" LABEL="CLARK" COLORVALUE="10" COLORLABEL="Accounting" SIZEVALUE="2450" />
        <nodes ID="7566" LABEL="JONES" COLORVALUE="20" COLORLABEL="Research" SIZEVALUE="2975" />
        <nodes ID="7788" LABEL="SCOTT" COLORVALUE="20" COLORLABEL="Research" SIZEVALUE="3000" />
        <nodes ID="7902" LABEL="FORD" COLORVALUE="20" COLORLABEL="Research" SIZEVALUE="3000" />
        <nodes ID="7369" LABEL="SMITH" COLORVALUE="20" COLORLABEL="Research" SIZEVALUE="800" />
        <nodes ID="7499" LABEL="ALLEN" COLORVALUE="30" COLORLABEL="Sales" SIZEVALUE="1600" />
        <nodes ID="7521" LABEL="WARD" COLORVALUE="30" COLORLABEL="Sales" SIZEVALUE="1250" />
        <nodes ID="7654" LABEL="MARTIN" COLORVALUE="30" COLORLABEL="Sales" SIZEVALUE="1250" />
        <nodes ID="7844" LABEL="TURNER" COLORVALUE="30" COLORLABEL="Sales" SIZEVALUE="1500" />
        <nodes ID="7876" LABEL="ADAMS" COLORVALUE="20" COLORLABEL="Research" SIZEVALUE="1100" />
        <nodes ID="7900" LABEL="JAMES" COLORVALUE="30" COLORLABEL="Sales" SIZEVALUE="950" />
        <nodes ID="7934" LABEL="MILLER" COLORVALUE="10" COLORLABEL="Accounting" SIZEVALUE="1300" />
        <nodes ID="8888" LABEL="Who am I?" COLORVALUE="green" COLORLABEL="unspecified" SIZEVALUE="2000"
            LINK="https://github.com/ogobrecht/d3-force-apex-plugin/wiki/API-Reference#nodelinktarget"
            INFOSTRING="This is a good question. Think about it." />
        <nodes ID="9999" LABEL="Where I am?" COLORVALUE="#f00" COLORLABEL="unspecified" SIZEVALUE="1000"
            LINK="https://github.com/ogobrecht/d3-force-apex-plugin/wiki/API-Reference#nodelinktarget"
            INFOSTRING="This is a good question. What do you think?" />
        <links FROMID="7839" TOID="7839" STYLE="dotted" COLOR="blue"
            INFOSTRING="This is a self link (same source and target node) rendered along a path with the STYLE attribute set to dotted and COLOR attribute set to blue." />
        <links FROMID="7698" TOID="7839" STYLE="dashed" />
        <links FROMID="7782" TOID="7839" STYLE="dashed" COLOR="red"
            INFOSTRING="This is a link with the STYLE attribute set to dashed and COLOR attribute set to red."/>
        <links FROMID="7566" TOID="7839" STYLE="dashed" />
        <links FROMID="7788" TOID="7566" STYLE="solid" />
        <links FROMID="7902" TOID="7566" STYLE="solid" />
        <links FROMID="7369" TOID="7902" STYLE="solid" />
        <links FROMID="7499" TOID="7698" STYLE="solid" />
        <links FROMID="7521" TOID="7698" STYLE="solid" />
        <links FROMID="7654" TOID="7698" STYLE="solid" />
        <links FROMID="7844" TOID="7698" STYLE="solid" />
        <links FROMID="7876" TOID="7788" STYLE="solid" />
        <links FROMID="7900" TOID="7698" STYLE="solid" />
        <links FROMID="7934" TOID="7782" STYLE="solid" />
    </data>


### JSON Notation Example

    {"data":
        {"nodes":[
            {"ID":"7839","LABEL":"KING is THE KING, you know?","COLORVALUE":"10","COLORLABEL":"Accounting","SIZEVALUE":"5000",
                "LABELCIRCULAR":true,"LINK":"http://apex.oracle.com/",
                "INFOSTRING":"This visualization is based on the well known emp table."},
            {"ID":"7698","LABEL":"BLAKE","COLORVALUE":"30","COLORLABEL":"Sales","SIZEVALUE":2850},
            {"ID":"7782","LABEL":"CLARK","COLORVALUE":"10","COLORLABEL":"Accounting","SIZEVALUE":2450},
            {"ID":"7566","LABEL":"JONES","COLORVALUE":"20","COLORLABEL":"Research","SIZEVALUE":2975},
            {"ID":"7788","LABEL":"SCOTT","COLORVALUE":"20","COLORLABEL":"Research","SIZEVALUE":3000},
            {"ID":"7902","LABEL":"FORD","COLORVALUE":"20","COLORLABEL":"Research","SIZEVALUE":3000},
            {"ID":"7369","LABEL":"SMITH","COLORVALUE":"20","COLORLABEL":"Research","SIZEVALUE":800},
            {"ID":"7499","LABEL":"ALLEN","COLORVALUE":"30","COLORLABEL":"Sales","SIZEVALUE":1600},
            {"ID":"7521","LABEL":"WARD","COLORVALUE":"30","COLORLABEL":"Sales","SIZEVALUE":1250},
            {"ID":"7654","LABEL":"MARTIN","COLORVALUE":"30","COLORLABEL":"Sales","SIZEVALUE":1250},
            {"ID":"7844","LABEL":"TURNER","COLORVALUE":"30","COLORLABEL":"Sales","SIZEVALUE":1500},
            {"ID":"7876","LABEL":"ADAMS","COLORVALUE":"20","COLORLABEL":"Research","SIZEVALUE":1100},
            {"ID":"7900","LABEL":"JAMES","COLORVALUE":"30","COLORLABEL":"Sales","SIZEVALUE":950},
            {"ID":"7934","LABEL":"MILLER","COLORVALUE":"10","COLORLABEL":"Accounting","SIZEVALUE":1300},
            {"ID":"8888","LABEL":"Who am I?","COLORVALUE":"green","COLORLABEL":"unspecified","SIZEVALUE":2000,
                "LINK":"https://github.com/ogobrecht/d3-force-apex-plugin/wiki/API-Reference#nodelinktarget",
                "INFOSTRING":"This is a good question. Think about it."},
            {"ID":"9999","LABEL":"Where I am?","COLORVALUE":"#f00","COLORLABEL":"unspecified","SIZEVALUE":1000,
                "LINK":"https://github.com/ogobrecht/d3-force-apex-plugin/wiki/API-Reference#nodelinktarget",
                "INFOSTRING":"This is a good question. What do you think?"}
            ],
        "links":[
            {"FROMID":"7839","TOID":"7839","STYLE":"dotted","COLOR":"blue",
             "INFOSTRING":"This is a self link (same source and target node) rendered along a path with the STYLE attribute set to dotted and COLOR attribute set to blue."},
            {"FROMID":"7698","TOID":"7839","STYLE":"dashed"},
            {"FROMID":"7782","TOID":"7839","STYLE":"dashed","COLOR":"red",
             "INFOSTRING":"This is a link with the STYLE attribute set to dashed and COLOR attribute set to red."},
            {"FROMID":"7566","TOID":"7839","STYLE":"dashed"},
            {"FROMID":"7788","TOID":"7566","STYLE":"solid"},
            {"FROMID":"7902","TOID":"7566","STYLE":"solid"},
            {"FROMID":"7369","TOID":"7902","STYLE":"solid"},
            {"FROMID":"7499","TOID":"7698","STYLE":"solid"},
            {"FROMID":"7521","TOID":"7698","STYLE":"solid"},
            {"FROMID":"7654","TOID":"7698","STYLE":"solid"},
            {"FROMID":"7844","TOID":"7698","STYLE":"solid"},
            {"FROMID":"7876","TOID":"7788","STYLE":"solid"},
            {"FROMID":"7900","TOID":"7698","STYLE":"solid"},
            {"FROMID":"7934","TOID":"7782","STYLE":"solid"}
            ]
        }
    }


## Example Queries


### Oracle - table emp

This query is the base for the shipped sample data:

    WITH
    nodes AS ( --> START YOUR NODES QUERY HERE
      SELECT XMLELEMENT( "nodes", xmlattributes(
             empno        AS id
           , ename        AS label
           , sal          AS sizevalue
           , d.deptno     AS colorvalue
         --, d.dname      AS colorlabel    -- optional, used for the graph legend
         --, 'http://...' AS link          -- optional
         --, 'some text'  AS infostring    -- optional, rendered as tooltip
         --, 'false'      AS labelcircular -- optional, overwrites the global labelsCircular
         --, 'http://...' AS image         -- optional, background image for a node instead of a fill color
         --, 'true'       AS "fixed"       -- optional | fixed, x and y are native D3 attributes
         --, 100          AS "x"           -- optional | they must be lowercase
         --, 100          AS "y"           -- optional | you can predefine a layout with these attributes
             ) ) AS xml_nodes
        FROM emp e join dept d on e.deptno = d.deptno --< STOP YOUR NODES QUERY HERE
    ),
    links AS ( --> START YOUR LINKS QUERY HERE
      SELECT XMLELEMENT( "links", xmlattributes(
             empno          AS fromid
           , NVL(mgr,empno) AS toid
         --, 'dashed'       AS style       -- optional, can be solid (default), dotted or dashed
         --, 'red'          AS color       -- optional, must be a HTML color code like green or #00ff00
         --, 'some text'    AS infostring  -- optional, rendered as tooltip
             ) ) AS xml_links
        FROM emp --< STOP YOUR LINKS QUERY HERE
    )
    SELECT XMLSERIALIZE( DOCUMENT( XMLELEMENT( "data",
            ( SELECT XMLAGG( xml_nodes ) FROM nodes ),
            ( SELECT XMLAGG( xml_links ) FROM links ) ) ) INDENT ) AS single_clob_result
      FROM DUAL


### Oracle - data model of current schema

With this query you can visualize the data model of the current schema. Tested on Oracle 11g. Some subqueries select more data then needed for the visualization - this could be a starting point for your own custom visualization.

ATTENTION: I tried to speed up the dictionary queries by using the with clause and filtering each subquery for the desired tables. Also, I tried to get the correct NOT NULL informations from the dictionary, since the nullable column in user_tab_columns does not reflect table level not null constraints. If you play around with the query to find an own solution you can run in massive performance problems when you join directly the dictionary views.

Many thanks to Adrian Billington for his excellent [article about working with long columns](http://www.oracle-developer.net/display.php?id=430).

    --> Working with long columns: http://www.oracle-developer.net/display.php?id=430
    --> The following helper function is needed to read the search condition:
    CREATE OR REPLACE FUNCTION get_long_search_condition( p_constraint_name IN VARCHAR2 )
       RETURN VARCHAR2
    AS
       v_return LONG;
       CURSOR c_search_condition
       IS
            SELECT search_condition
              FROM user_constraints
             WHERE constraint_name = p_constraint_name;
    BEGIN
       OPEN c_search_condition;
       FETCH c_search_condition INTO v_return;
       CLOSE c_search_condition;
       RETURN SUBSTR( v_return, 1, 4000 );
    END;

    WITH --> filter your tables here, all other queries use tabs as filter for performance reasons
        tabs
         AS (  SELECT table_name
                    , NVL( num_rows, 0 ) AS num_rows
                    , CASE --> used for coloring the nodes in the graph, align this to your needs
                         WHEN table_name LIKE 'APEX$%' THEN 'APEX websheet apps'
                         WHEN table_name LIKE 'DEMO%' THEN 'Sample database app'
                         WHEN table_name in ('EMP', 'DEPT') THEN 'The well known emp & dept tables'
                         ELSE 'uncategorized tables'
                      END
                         AS table_group
                 FROM user_tables
                WHERE table_name NOT LIKE 'PLSQL%')
       , cons
         AS (  SELECT owner
                    , constraint_name
                    , constraint_type
                    , table_name
                    , get_long_search_condition( constraint_name ) AS search_condition
                    , r_owner
                    , r_constraint_name
                    , delete_rule
                    , status
                 FROM user_constraints
                WHERE table_name IN (SELECT table_name FROM tabs))
       , concols
         AS (  SELECT owner
                    , constraint_name
                    , table_name
                    , column_name
                    , position
                 FROM user_cons_columns
                WHERE table_name IN (SELECT table_name FROM tabs))
       , connotnulls
         AS ( --> because of primary keys and not null check constraints we have to select distinct here
             SELECT   DISTINCT table_name, column_name, nullable
                 FROM (  SELECT c.table_name
                              , cc.column_name
                              , c.constraint_name
                              , c.constraint_type
                              , c.search_condition
                              , 'N' AS nullable
                           FROM cons c JOIN concols cc ON c.constraint_name = cc.constraint_name
                          WHERE     c.status = 'ENABLED'
                                AND (   c.constraint_type = 'P'
                                     OR     c.constraint_type = 'C'
                                        AND REGEXP_COUNT( TRIM( c.search_condition )
                                                        ,    '^"{0,1}'
                                                          || cc.column_name
                                                          || '"{0,1}\s+is\s+not\s+null$'
                                                        , 1
                                                        , 'i' ) = 1 )))
       , tabcols
         AS (  SELECT t.table_name
                    , t.column_name
                    , t.data_type
                    , t.data_length
                    , t.data_precision
                    , t.data_scale
                    , t.nullable AS nullable_dict --> dict does not recognize table level not null constraints: working with long columns: http://www.oracle-developer.net/display.php?id=430
                    , NVL( n.nullable, 'Y' ) AS nullable_cons
                 FROM user_tab_columns t
                      LEFT JOIN connotnulls n
                         ON     t.table_name = n.table_name
                            AND t.column_name = n.column_name
                WHERE t.table_name IN (SELECT table_name FROM tabs))
       , fks
         AS (  SELECT concols.table_name AS source_table
                    , r_concols.table_name AS target_table
                    , cons.status
                    , tabcols.nullable_cons
                 FROM cons
                      JOIN concols ON cons.constraint_name = concols.constraint_name
                      JOIN concols r_concols ON cons.r_constraint_name = r_concols.constraint_name
                      JOIN tabcols
                         ON     concols.table_name = tabcols.table_name
                            AND concols.column_name = tabcols.column_name
                WHERE     cons.constraint_type = 'R'
                      AND cons.status = 'ENABLED')
       , nodes
         AS ( --> START YOUR NODES QUERY HERE
             SELECT   XMLELEMENT( "nodes"
                                , xmlattributes( table_name AS id
                                               , table_name AS label
                                               , table_group AS colorvalue
                                               , num_rows AS sizevalue ) )
                         AS xml_nodes
                 FROM tabs --< STOP YOUR NODES QUERY HERE
                          )
       , links
         AS ( --> START YOUR LINKS QUERY HERE
             SELECT   XMLELEMENT( "links"
                                , xmlattributes( source_table AS fromid
                                               , target_table AS toid
                                               , CASE nullable_cons
                                                    WHEN 'Y' THEN 'dashed'
                                                    WHEN 'N' THEN 'solid'
                                                 END AS style )
                                , status )
                         AS xml_links
                 FROM fks --< STOP YOUR LINKS QUERY HERE
                        )
      SELECT XMLSERIALIZE( DOCUMENT ( XMLELEMENT( "data"
                                                , ( SELECT XMLAGG( xml_nodes ) FROM nodes )
                                                , ( SELECT XMLAGG( xml_links ) FROM links ) ) )
                           INDENT )
                AS single_clob_result
        FROM DUAL


## API Methods


### Command And Helper Methods


#### start()

This method starts the graph. You can configure your graph with all the available methods, but without the start method your changes will NOT take effect. You can pass new data ([XML Notation Example](#xml-notation-example), [JSON Notation Example](#json-notation-example)) to the start method. Data can be a XML string, JSON string or JavaScript object (JSON). If you use the APEX plugin, then the start method internally does the AJAX call to your Oracle database, but you can prevent this behavior by passing a data to this method. This also means, that you can use data from a textarea or a report for the APEX plugin, to overwrite the existing data and you do not need to configure any query to run this plugin. If you do so and you do not pass data to the start method on the very first call, then the plugin provides sample data - it is the same data with the [APEX online demo] (https://apex.oracle.com/pls/apex/f?p=18290) of this plugin, there is no query configured and you get therefor the sampledata :-)


#### render()

The render method does the same as the [start](#start) method - the only difference is, that the render method does not try to load data, if you use the APEX plugin. You can use this method after changing options which need a render cycle to take the changes into effect:  

    example.minNodeRadius(4).maxNodeRadius(20).render();


#### resume()

The resume method restarts only the force on your graph without a render cycle. This saves CPU time and can be useful if you change only things in your graph who do not need rendering to taking into effect:

    example.releaseFixedNodes().resume();


#### zoom()

This method expects three parameters: centerX, centerY, viewportWidth. If zoomMode is set to true, then the graph is centered to the given position and scaled to the calculated scale factor (effective graph with / viewportWidth). The reason to have a viewportWidth instead of a scale factor is, that you can rely on given data like the coordinates and radius of a node without calculating the scale factor by yourself - you define your desired viewport width and the zoom method is calculating the neccesary scale factor for this viewport width. If the calculated scale factor is less then or greater then the configured minimum and maximum scale factors, then these configured scale factors are used. The reason for this a good user experience, since the graph would be otherwise falling back on these scale factors when the user is scaling the graph by mouse or touch events. Example

    var node = example.nodeDataById('9999');
    example.zoom(node.x, node.y, node.radius * 6);


#### zoomSmooth()

This method does the same as the [zoom](#zoom) method - the difference is, that the zoom is animated in a nice way and there is a optional fourth parameter for the duration of the transition, which defaults to 1500ms. Example:

    var node = example.nodeDataById('8888');
    example.zoomSmooth(node.x, node.y, node.radius * 6); // default duration of 1500ms

    var node = example.nodeDataById('9999');
    example.zoomSmooth(node.x, node.y, node.radius * 6, 3000); // duration of 3000ms


#### transform()

Behaves like a normal getter/setter (the zoom and zoomSmooth methods implements only setters) and can be used in the
conf object to initialize the graph with different translate/scale factors than [0,0]/1 - works only, if the zoomMode
is set to true - the current transform value(an object) is rendered in the customization wizard conf object text area
like all other options when the current value is different then the default value {"translate":[0,0],"scale":1}.

    example.transform({"translate":[100,100],"scale":0.5});

    var currentTransform = example.transform();


#### moveFixedNodes(x,y)

Command method (has no get or set function). Moves all fixed nodes in the provided direction:

    example.moveFixedNodes(10,-5).resume();

adds 10 to x position and -5 to y position on all fixed nodes. ATTENTION: If alignFixedNodesToGrid is set to true this can have unexpected behavior - you must then provide values greater then gridSize halved to see any changes on your graph, otherwise the positions are falling back to the nearest (current) grid position.


#### releaseFixedNodes()

Command method (has no get or set function and expects no parameter): Release all fixed (pinned) nodes:

    example.releaseFixedNodes().resume();


#### positions()

Numeric. Gets or sets the current positions of all nodes. This lets you save and load a specific layout or modify the current positions. Works nice together with the [pinMode](#pinmode):

    // get current positions: Array of objects like [{"ID":"7839","x":200,"y":100,"fixed":1},...])
    var pos = example.positions();
    // set positions
    example.positions(pos.map(function(p){ p.x += 10; return p; })).resume();

    // all in one ;-)
    example.positions( example.positions().map(function(p){ p.x += 10; return p; }) ).resume();


#### sampleData()

Gets or sets the sample data. This makes only sense before the first start, because only on the first start without data available the sample data is used. After the first start you can provide new data with the start method. Example:

    //first start
    example.sampleData('<node>...').start();

    //later
    example.start('<node>...');


#### data()

Returns the current graph data as JSON object. This method expects no parameter and terminates the method chain. Example:

    //JSON object
    example.data();

    //stringified JSON object
    JSON.stringify(example.data());


#### nodeDataById()

String. Returns the data from a specific node as JSON object. This method expects a node ID as parameter and terminates the method chain. Example:

    //get the data from the node with the ID 8888
    example.nodeDataById('8888');

    //get the data from the node with the ID 'myAlphanumericID'
    example.nodeDataById('myAlphanumericID');


#### showLoadingIndicator()

Command method, boolean, shows or hides the loading indicator:

    // Show:
    example.showLoadingIndicator(true);

    // Hide:
    example.showLoadingIndicator(false);


#### domParentWidth()

Returns the current with of the graphs DOM parent. This method expects no parameter and terminates the method chain.

If the option useDomParentWidth is set to true, then this is the effective width of the graph - independent of the configured width.


#### options()

Get and set the whole configuration object with one call. Ouput includes all options, who are accessible via the API methods including the registered event functions.


#### optionsCustomizationWizard()

Get and set the whole configuration object with one call. Output includes only the options, who are accessible via the customization wizard.


#### customize()

Boolean. Gets or sets the customize status. If enabled, the customizing wizard is opened, otherwise closed.

    var example = netGobrechtsD3Force();
    example.customize(true).start();


#### debug()

Boolean. Gets or sets the debug mode. When debug is enabled, there is a link rendered in the SVG to start the customize wizard and debug messages are written to the console.


#### inspect()

Shows the current closure object, which holds all functions, variables and data. This method expects no parameter and terminates the method chain.


#### version()

Shows the current plugin version. This method expects no parameter and terminates the method chain.


### Node Render Options


#### minNodeRadius()

Numeric. The minimum node radius. Each node radius is calculated by its SIZEVALUE attribute in a range between the minimum and the maximum node radius.


#### maxNodeRadius()

Numeric. The maximum node radius. Each node radius is calculated by its SIZEVALUE attribute in a range between the minimum and the maximum node radius.


#### colorScheme()

Can be "color20", "color20b", "color20c", "color10" or "direct".  

The first four use the color functions provided by D3, which return up to 20 colors for the given keywords for your data attribute COLORVALUE - this can be a text like a department name or a postal zip code. With the last option you can provide direct css color values in your data like blue or #123456.


#### dragMode()

Boolean. If true, the nodes are draggable.


#### pinMode()

Boolean. If true, the nodes are fixed (pinned) at the end of a drag event.


#### nodeEventToStopPinMode()

String. Can be "none", "click", "dblclick" and "contextmenu" and defines, which event will release a node. This releasing of a node is sometimes a bit unstable (not on the code side, but on the visualizing side) and depends on the next tick event. You have to play around with this. If you want only all nodes to be released you can simply set the pin mode to false and start the graph.


#### onNodeContextmenuPreventDefault()

Boolean. If true, the context menu default browser action on the nodes are prevented. This could be useful, if you want to implement an own context menu for the nodes.


#### nodeEventToOpenLink()

String. Can be "none", "click", "dblclick" or "contextmenu". Works only for nodes, who have a filled LINK attribute.


#### nodeLinkTarget()

String. This text is used as the link target, when a node has a LINK attribute.

There are three special keywords: "none", "nodeID" and "domContainerID". If you use "none", the link is opened in the same window/tab where your graph is currently shown. If you use "nodeID", the ID of the currently clicked node is used as the target attribute, this means - you get one window/tab for each node in your graph - when you click a second time on the same node, the window/tab is reused. The same with the keyword "domContainerID" - you get one window/tab for each graph on your page - when you click a second time on the same node, the window/tab is reused.

Anything else is not interpreted - your given text is simply used as the target attribute of the link. This is also the case for the second option in the customize wizard called "_blank". If you use this, then each click on a node opens in a new window/tab. You are not restricted to use only the predefined select options. It is up to you to overwrite the value in your configuration object. As an example: If you want to have always the same window/tab for each click on a node, then simply provide a text here, that is fit your needs e.g. "myOwnWindowName".


#### showLabels()

Boolean. If true, labels are rendered on top of the nodes.


#### labelsCircular()

Boolean. If true, then the labels are rendered along a path around the nodes.

You can overwrite this attribute on node level by setting a attribute called LABELCIRCULAR on the node to true or false. As an example you can see this in the online demo on the node named KING.

ATTENTION: If you set the LABELCIRCULAR attribute on a specific or all nodes, then the global configuration parameter labelsCircular has no effect on these nodes and is also not changeable in the customize wizard.


#### labelDistance()

Numeric. The distance of a label from the nodes outer border.


#### preventLabelOverlappingOnForceEnd()

Boolean. If set to true the labels are aligned with a simulated annealing function to prevent overlapping when the graph is cooled down (correctly on the force end event and only on labels, who are not circular).


#### labelPlacementIterations()

Numeric. The number of iterations for the preventLabelOverlappingOnForceEnd function - default is 250 - as higher
the number, as higher the quality of the result. For details refer to the description of the simulated annealing
function of the author Evan Wang under https://github.com/tinker10/D3-Labeler.


#### showTooltips()

Boolean. If true and you provided in your source data an attribute INFOSTRING, then a tooltip is shown by hovering a node.


#### tooltipPosition()

Can be "node", "svgTopLeft" or "svgTopRight".


#### alignFixedNodesToGrid()

Boolean. If true, fixed nodes are aligned to the nearest grid position on the drag end event. You can pin nodes, when pinMode is set to true or by delivering nodes with the attribute "fixed" set to true and a "x" and "y" attribute with the position. If you have already fixed nodes on your graph you can also set this attribute at runtime and resume the force:

    example.alignFixedNodesToGrid(true).resume()


#### gridSize()

Number. The grid size of the virtual grid for the option [alignFixedNodesToGrid](#alignfixednodestogrid):

    example.gridSize(50).alignFixedNodesToGrid(true).resume()


### Link Render Options


#### linkDistance()

Numeric. The distance between nodes centers.


#### showLinkDirection()

Boolean. If true, you get an marker at the end of a link.


#### showSelfLinks()

Boolean. If true, then links with the same source and target are rendered along a path around the node bottom.


#### selfLinkDistance()

Numeric. The distance of the self link path around a node.


### Graph Render Options


#### useDomParentWidth()

Boolean. If true, the width of the chart(SVG element) is aligned to its DOM parent element.


#### width()

Numeric. The width of the chart.


#### height()

Numeric. The height of the chart.


#### setDomParentPaddingToZero()

Boolean. If true, the parent DOM element of the graph gets the style { padding: 0px; }. If set to false, this style is removed from the DOM parent of the graph.


#### showBorder()

Boolean. If true, a class named border is added to the SVG element, if false the class will be removed.

It is up to you to change the css for this class. The default is "1px solid silver" with a border radius of 5px.


#### showLegend()

Boolean. If true, a legend for all COLORVALUEs in the node data is rendered in the bottom left corner of the graph.


#### showLoadingIndicatorOnAjaxCall()

Boolean. If true, a loading indicator is shown when used as a APEX plugin during the AJAX calls. If you want to show
the loading indicator in a standalone implementation you can show and hide the loading indicator directly with the API
method [showLoadingIndicator] (#showloadingindicator):

    // Show:
    example.showLoadingIndicator(true);

    // Hide:
    example.showLoadingIndicator(false);


#### lassoMode()

Boolean. If true, you can select nodes with a lasso.

See also [onLassoStartFunction](#onlassostartfunction) and [onLassoEndFunction](#onlassoendfunction)


#### zoomMode()

Boolean. If true, you can zoom and pan the graph.

ATTENTION: When zoomMode is set to true then the lassoMode is only working with the pressed alt or shift key .

KNOWN BUG: In iOS it is after the first zoom event no more possible, to drag a node - instead the whole graph is
moved - this is, because iOS Safari provide a wrong event.target.tagName. Also a problem: your are not able to press
the alt or shift key - if you want to use lasso and zoom together on a touch device, you have to provide a workaround.
One possible way is to provide a button, which turns zoom mode on and off with the API zoomMode method - then the user
has the choice between these two modes - not comfortable, but working.


#### minZoomFactor()

Number. The minimum possible zoom factor.


#### maxZoomFactor()

Number. The maximum possible zoom factor.


#### autoRefresh()

Boolean. If true, the graph is refreshed automatically. This makes only sense when running as APEX plugin - here you have the SQL queries for loading new data with AJAX. If you run your code standalone, you have to provide new data as a parameter in the start or render method and therefore you have to use your own auto refresh logic.


#### refreshInterval()

Numeric. The refresh interval in milliseconds.


#### chargeDistance()

Numeric. Gets or sets the maximum distance over which charge forces are applied. For more informations have a look at the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#chargeDistance). This option is not shown in the customize wizard.


#### charge()

Numeric. Gets or sets the charge strength to the specified value. For more informations have a look at the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#charge).


#### gravity()

Numeric. Gets or sets the gravitational strength to the specified numerical value. For more informations see the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#gravity).


#### linkStrength()

Numeric. Gets or sets the strength (rigidity) of links to the specified value in the range [0,1]. For more informations see the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#linkStrength).


#### friction()

Numeric. Gets or sets the friction coefficient to the specified value. For more informations have a look at the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#friction).


#### theta()

Numeric. Gets or sets the Barnes–Hut approximation criterion to the specified value. For more informations see the [D3 API Reference](https://github.com/mbostock/d3/wiki/Force-Layout#theta).


### Event Functions


#### onNodeMouseenterFunction()

Function. Gets or sets the function for the node mouseenter event.

In the first two parameters you get the event and the d3 node data, inside your function you have access to the DOM node with the this keyword.

    example.onNodeMouseenterFunction(
        function(event, data){
          console.log("Node mouse enter - event:", event);
          console.log("Node mouse enter - data:", data);
          console.log("Node mouse enter - this:", this);
        }
    );


If used as APEX plugin you can also create an APEX dynamic action on the component event "Node Mouse Enter [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Node mouse enter - event:", this.browserEvent);
    console.log("Node mouse enter - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.


#### onNodeMouseleaveFunction()

Function. Gets or sets the function for the node mouseleave event.

In the first two parameters you get the event and the d3 node data, inside your function you have access to the DOM node with the this keyword.

    example.onNodeMouseleaveFunction(
        function(event, data){
          console.log("Node mouse leave - event:", event);
          console.log("Node mouse leave - data:", data);
          console.log("Node mouse leave - this:", this);
        }
    );

If used as APEX plugin you can also create an APEX dynamic action on the component event "Node Mouse Leave [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Node mouse leave - event:", this.browserEvent);
    console.log("Node mouse leave - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.


#### onNodeClickFunction()

Function. Gets or sets the function for the node click event.

In the first two parameters you get the event and the d3 node data, inside your function you have access to the DOM node with the this keyword.

    example.onNodeClickFunction(
        function(event, data){
          console.log("Node click - event:", event);
          console.log("Node click - data:", data);
          console.log("Node click - this:", this);
        }
    )

If used as APEX plugin you can also create an APEX dynamic action on the component event "Node Click [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Node click - event:", this.browserEvent);
    console.log("Node click - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.


#### onNodeDblclickFunction()

Function. Gets or sets the function for the node dblclick event.

In the first two parameters you get the event and the d3 node data, inside your function you have access to the DOM node with the this keyword.

    example.onNodeDblclickFunction(
        function(event, data){
          console.log("Node double click - event:", event);
          console.log("Node double click - data:", data);
          console.log("Node double click - this:", this);
        }
    );

If used as APEX plugin you can also create an APEX dynamic action on the component event "Node Double Click [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Node double click - event:", this.browserEvent);
    console.log("Node double click - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.


#### onNodeContextmenuFunction()

Function. Gets or sets the function for the node contextmenu event.

In the first two parameters you get the event and the d3 node data, inside your function you have access to the DOM node with the this keyword.

    example.onNodeContextmenuFunction(
        function(event, data){
          console.log("Node contextmenu - event:", event);
          console.log("Node contextmenu - data:", data);
          console.log("Node contextmenu - this:", this);
        }
    );

If used as APEX plugin you can also create an APEX dynamic action on the component event "Node Contextmenu [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Node contextmenu - event:", this.browserEvent);
    console.log("Node contextmenu - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.


#### onLinkClickFunction()

Function. Gets or sets the function for the link click event.

In the first two parameters you get the event and the d3 node data, inside your function you have access to the DOM node with the this keyword.

    example.onLinkClickFunction(
        function(event, data){
          console.log("Link click - event:", event);
          console.log("Link click - data:", data);
          console.log("Link click - this:", this);
        }
    )

If used as APEX plugin you can also create an APEX dynamic action on the component event "Link Click [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Link click - event:", this.browserEvent);
    console.log("Link click - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.

Attention: It is not so easy to click a link, because the links are so narrow - if this option is needed I recommend to switch on the zoom mode - with zoom and pan it feels very natural to click links.


#### onLassoStartFunction()

Function. Gets or sets the function for the lassostart event.

In the first two parameters you get the event and the d3 lasso data, inside your function you have access to the DOM node with the this keyword. In case of the lasso this is refering the svg container element, because the lasso itself is not interesting.

    example.onLassoStartFunction(
        function(event, data){
          console.log("Lasso start - event:", event);
          console.log("Lasso start - data:", data);
          console.log("Lasso start - this:", this);
        }
    );

If used as APEX plugin you can also create an APEX dynamic action on the component event "Lasso Start [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Lasso start - event:", this.browserEvent);
    console.log("Lasso start - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.


#### onLassoEndFunction()

Function. Gets or sets the function for the lassoend event.

In the first two parameters you get the event and the d3 lasso data, inside your function you have access to the DOM node with the this keyword. In case of the lasso this is refering the svg container element, because the lasso itself is not interesting.

    example.onLassoEndFunction(
        function(event, data){
          console.log("Lasso end - event:", event);
          console.log("Lasso end - data:", data);
          console.log("Lasso end - this:", this);
        }
    );

If used as APEX plugin you can also create an APEX dynamic action on the component event "Lasso End [D3 - Force Layout]" on your graph region. If you do so, you can access the event and data by executing JavaScript code in this way:

    console.log("Lasso end - event:", this.browserEvent);
    console.log("Lasso end - data:", this.data);

Please refer also to the APEX dynamic action documentation and keep in mind, that the data is the same in both ways but the event differs, because APEX provide a jQuery event and the Plugin the D3 original event.
