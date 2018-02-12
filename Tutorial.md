The whole pipeline can be split into ** steps.

# ****Step 1** Create objects of 5 main classes.**

         DBManager dbutils = new DBManager();
         NetworkManager nutils = new NetworkManager();
         PathwayManager putils = new PathwayManager();
         CentralityManager outils = new CentralityManager();
         Network nw = new Network();

****Step 2** Load network.**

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

The command `nutils.build_map_of_neighbors(nw);` is required to create a map of direct neighbors for each node, `nw` -- is a network object.
         
****Step 3** Analysis.**

First, load the source/target lists (e.g. "hit list" and "list of final implementers"):

        nutils.load_hitlist_and_finalimpl(file_list1, file_list2, HGNC_nomenclature);

where `file_list1` -- source list, `file-list2` -- target list, `HGNC_nomenclature` -- a link to a crossmap of HGNC gene ids - HGNC official gene symbols (available in folder \NetworkFiles).

Then, find all possible linear paths between source and target points:

        nutils.find_pathway_for_list_BF_algorithm_ppi(nw, HGNC_nomenclature, max_length, output_file, prefix);

where `nw` -- is a network object, `HGNC_nomenclature` -- a link to a crossmap of HGNC gene ids - HGNC official gene symbols, `max_length` -- maximum length of a pathway, `output_file` -- output file, `prefix` -- all pathways will have an id which starts with prefix, followed by a unique number: e.g. PRFX1, PRFX2, .. 