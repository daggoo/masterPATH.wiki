The whole pipeline can be split into ** steps.

**Step 1** Create objects of 5 main classes.

         DBManager dbutils = new DBManager();
         NetworkManager nutils = new NetworkManager();
         PathwayManager putils = new PathwayManager();
         CentralityManager outils = new CentralityManager();
         Network nw = new Network();

**Step 2** Load network.

This can be done either by loading existing network from tab file:

         nw.loadNetworkfromfile(file_nodes, file_interactions);
         nutils.build_map_of_neighbors(nw);

where `file_nodes` -- file with information on nodes, `file_interactions` -- file with information on interactions (see file formats for details);

or by loading databases and integrating them into one network:

         nw.loadNetwork2(nutils, putils, outils, dbutils);
         nutils.build_map_of_neighbors(nw);


One can save a network to a file by using 

         nw.saveNetworktofile(file_nodes, file_interactions);

where `file_nodes` -- file with information on nodes, `file_interactions` -- file with information on interactions.

The `nutils.build_map_of_neighbors(nw);` is required to create a map of direct neighbors for each node.
         
