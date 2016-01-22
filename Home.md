### A few questions regarding CyREST implementations

* Visual properties "NODE_PAINT" and "NODE_SELECTED_PAINT" seem to update each other, while the "NODE_PAINT" does not update the standard color of the node when not selected. Would it be possible to change the latter please?
* Could you please give an example of changing the NODE_CUSTOMGRAPHICS_1 visual property to use a custom image from the web, e.g. the Google logo (for setNodeImageDirect)?
* Could we add a EDGE_SOURCE_ARROW_TRANSPARENCY (for setEdgeTargetArrowOpacityDirect) as visual property and the same for the target arrow?
* Could we get the visual property EDGE_LABEL_POSITION please (for setEdgeLabelPositionDirect)?
* Currently it is only possible to save a network as cys and not as glm. Could we please add this feature?
* For the function GET SUID LIST OF NETWORKS, it would be nice to also get the names/titles of the networks.
* For CREATE A SUBNETWORK FROM SELECTED NODES AND EDGES, could we please pass in a name for the new network, such that the title will be the title that was passed in?

Thank you so much for your help with the implementation!

## For us to review
* check setDefaultNodeShape and setNodeShapeRule prints error but executes fine
      