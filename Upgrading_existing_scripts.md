The major version change from RCy3 1.x.x to 2.x.x involves a major conceptual change in translating Cytoscape into R via CyREST.  This allows for easier R script writing and package maintenance. Unfortunately, this also means that existing scripts written against older versions of RCy3 will not work and the upgrade can not be automated. 

Here are some tips for upgrading existing scripts to work with RCy3 2.0.0 and greater.

1. CytosacpeConnection and CytoscapeWindow classes are no longer used. 
   * You can delete all references to CytoscapeConnections and cc variables. 
   * In *some* cases, you can replace references to CytoscapeWindow with createNetworkFromGraph, which returns a network SUID (rather than an R object). In general, you can either swap in network SUIDs for CytoscapeWindow or cw variables. And in *most* cases where you are dealing with the *current* network (i.e., currently selected network in Cytoscape), you can simply delete cw from your code.
2. Most functions containing "Window" in their name have been renamed to "Network". E.g., getAllWindows -> getAllNetworks and deleteWindow -> deleteNetwork. Most of these have been deprecated so they will work for a while longer, but will eventually be removed from the package and should be updated.

