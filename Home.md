###Missing functions which require a new implementation in CyREST

Priority 1 means highest priority. A more detailed explanation can be found here: http://rcytoscape.systemsbiology.net/versions/current/index.html or here:
https://github.com/tmuetze/Bioconductor_RCy3_the_new_RCytoscape/tree/master/man while the latter is more up-to-date.

##Priority 1
* dockPanel
* floatPanel
* getLayoutPropertyNames
* getLayoutPropertyType
* getLayoutPropertyValue
* hidePanel
* selectFirstNeighborsOfSelectedNodes
* showGraphicsDetails
* getViewCoordinates (this returns the top x coordinate, the bottom x coordiante, the top y coordinate and the bottom y coordinate)

##Priority 2
* hideSelectedEdges
* hideSelectedNodes
* setWindowSize

##Priority 3
* fitSelectedContent
* hideAllPanels
* hideNodes
* raiseWindow (brings the window/view in the foreground (if several ones are open and the one of interest is not at the top/in the foreground)
* setTooltipDismissDelay
* setTooltipInitialDelay
* unhideAll
* unhideNodes

##Priority 4
* clearMsg
* getLayoutNameMapping (includes both the name of the layout as well as a short explanation, e.g.	`Inverted Self-Organizing Map Layout` [1] "isom")
* msg
* setEdgeSourceArrowOpacityDirect (can we do this with the new Cytoscape?)
* setEdgeTargetArrowOpacityDirect (can we do this with the new Cytoscape?)

## A few other questions
* could you please give an example of changing the NODE_CUSTOMGRAPHICS_1 visual property to use a custom image from the web, e.g. the Google logo (for setNodeImageDirect)?
* could we add a EDGE_SOURCE_ARROW_TRANSPARENCY (for setEdgeTargetArrowOpacityDirect) as visual property and the same for the target arrow?
* Could we get the visual property EDGE_LABEL_POSITION please (for setEdgeLabelPositionDirect)?
* We are having difficulties with the visual property "EDGE_PAINT" which does not seem to work. Instead we used EDGE_STROKE_UNSELECTED_PAINT for coloring edges. Is this correct?
* Continuous mapping for the visual property EDGE_WIDTH requires a string rather than a double (for setEdgeLineWidthRule). Could this be changed to double please?
* Would it be possible to get images of the network also as jpg and pdf, in addition to png (for saveImage)?
* The "getSelectedNodes" does not work even though it follows the same format as other functions. Could it be possible that there is something wrong with the url: paste(obj@uri, version, "networks", net.SUID, "nodes?column=selected&query=true", sep="/")?
* Currently it is only possible to save a network as cys and not as glm (for saveNetwork). Could we please add this feature?
* For the function GET SUID LIST OF NETWORKS, it would be nice to also get the names/titles of the networks.
* For CREATE A SUBNETWORK FROM SELECTED NODES AND EDGES, could we please pass in a name for the new network, such that the title will be the title that was passed in?
* http://localhost:1234/v1/styles/default produces a 500, along with a view other visual styles.
* Is it possible that there is an API error in setCenter?

resource.uri <- paste(obj@uri, version, "networks", net.suid, "views", view.SUID, "network/NETWORK_CENTER_X_LOCATION", sep="/")

new.x.coordinate.JSON <- toJSON(list(list(visualProperty="NETWORK_CENTER_X_LOCATION", value=x))) for x and y


List of all functions and their status:
https://docs.google.com/spreadsheets/d/18kDntoAnRiMyxcd8jgZvyDDIA-4izdJoRUtoXEU7Fe0/edit?pli=1#gid=1432355538

Thank you so much for your help with the implementation!

## For us to review
* check setDefaultNodeShape and setNodeShapeRule prints error but executes fine
      