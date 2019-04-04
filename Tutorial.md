The whole pipeline can be split into 3 steps.

****Step 1** Create objects of 5 main classes.**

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

         nw.integrateNetwork(nutils, putils, outils, dbutils, dbs);
         nutils.build_map_of_neighbors(nw);

where `dbs` is an array of 0s and 1s of size 8. In this array, position 0 is reserved for HPRD db, position 1 for HIPPUE db, position 2 for Signor db, position 3 for Signalink db, position 4 for KEGG, position 5 for transMir db, position 6 for mirTarBase db, position 7 for tFacts db. If you would like to include a db to a network put 1 in its position, put 0 in its position if you prefer a network without this database.

One can save a network to a file by using 

         nw.saveNetworktofile(file_nodes, file_interactions);

where `file_nodes` -- file with information on nodes, `file_interactions` -- file with information on interactions.

The command `nutils.build_map_of_neighbors(nw);` is required to create a map of direct neighbors for each node, `nw` -- is a network object.
         
****Step 3** Analysis.**

**3.1** First, load the source/target lists (e.g. "hit list" and "list of final implementers"):

        nutils.load_hitlist_and_finalimpl(file_list1, file_list2, HGNC_nomenclature);

where `file_list1` -- source list, `file-list2` -- target list, `HGNC_nomenclature` -- a link to a crossmap of HGNC gene ids - HGNC official gene symbols (available in folder \NetworkFiles).

**3.2** Then, find all possible linear paths between source and target points:

        nutils.find_pathway_for_list_BF_algorithm(nw, HGNC_nomenclature, max_length, output_file, prefix);

where `nw` -- is a network object, `HGNC_nomenclature` -- a link to a crossmap of HGNC gene ids - HGNC official gene symbols, `max_length` -- maximum length of a pathway, `output_file` -- output file, `prefix` -- all pathways will have an id which starts with prefix, followed by a unique number: e.g. PRFX1, PRFX2, .. 

**3.3** Then, find the shortest pathways from these pathways of four different types : with all protein-protein interactions (PPI), with at least one transcription factor - gene (TF - gene) interactions, with at least one miRNA - mRNA interaction, with at least one metabolic interaction. 

        putils.find_the_shortest_paths(input_file, output_file, nw, nutils.hg, nutils.fpl, d1, d2, d3, d4);

where `input_file` - input file from the previous step, `output_file` -- output file, `nw` -- network, `nutils.hg` -- a map of source points, `nutils.fpl` -- a map of target points (both maps are created automatically after calling `nutils.load_hitlist_and_finalimpl()` method), `d1, d2, d3, d4` -- if not zero, the method finds not only the shortest pathways but also the shortest plus 'd' interactions, d1 - for PPI paths, d2 - for TF-gene paths, d3 - for miRNA-mRNA paths, d4 - for metabolic paths: e.g. suppose the length of the shortest PPI pathway is 2 interactions; if d1 = 0 then the method will find all PPI paths of the length 2 interactions, if d1 = 2 then the method will find PPI paths of the length of 2, 3 and 4 interactions.

**3.4** Then, find short intermediate paths and add information (degree, centrality, official gene symbols):

        putils.add_connectivity_to_pathways(nw, input_file, output_file);

 -- calculates degree of the shortest pathways as the maximum degree of a node from the pathway. `nw` -- network, `input_file` -- input file with pathways, `output_file` -- output file.
       
        outils.calculate_centrality_scores_for_paths_ppi(nw, input_file, output_file, minimum_length, maximum_length);

-- finds all intermediate paths in the set of pathways and calculates centrality scores of these paths in a subnetwork created with these pathways. `nw` -- network, `input_file` -- input file with pathways, `output_file` -- output file, `minimum length` -- minimum length of an intermediate path, `maximum_length` -- maximum length of an intermediate path.

        outils.add_hgnc_symbols_to_paths(input_file, output_file, nw, HGNC_nomenclature);

-- adds official HGNC gene symbols. `input_file` - input file from previous step, `output_file` -- output file, `nw` -- network, `HGNC_nomenclature` -- a link to a crossmap of HGNC gene ids - HGNC official gene symbols.


        outils.calculate_paths_degree(input_file, input_file_pathways_degree, output_file);
    
-- adds information on the pathway with maximum degree that yields particular short intermediate paths. `input_file` -- input file with short intermediate paths, `input_file_pathways` -- file from `putils.add_connectivity_to_pathways`, `output_file` -- output file. 

**3.5** Calculating statistical significance of the centrality scores.

        rand.permute_phenotype_label(nw, nutils, putils, outils, dbutils, file1, prefix, number_of_permutations,  HGNC_nomenclature);
        rand.calculate_p_values_phenotype_label_permutation_ppi(nw, nutils, putils, outils, dbutils, file1, file2, file3, n1, HGNC_nomenclature);

`nw` -- network, `nutils` -- NetworkManager object, `putils` -- PathwayManager object, `outils` -- CentralityManager object, `dbutils` -- DatabaseManager object, `number_of_permutations` -- number of permutations (usually 1000), `prefix` -- text prefix for generating the shortest paths IDs, `HGNC_nomenclature` -- a link to a crossmap of HGNC gene ids - HGNC official gene symbols.