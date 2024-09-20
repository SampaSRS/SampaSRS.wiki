# Data decoder

The data processing chain starts with `sampa_decoder`. Use it to process _.raw_ files into _.root_ TTres:

    ./sampa_decoder file.raw

It is possible to set a run with the FEC internal trigger and take just baselines to create a pedestal files. We can use it to later configure the zero suppression runs use the following command:

    ./create_pedestal file_with_baselines.root

In the future this feature may be automated :neutral_face:. For now, this command will generate a configuration (.txt) file that contains the commands to supress each channel with the calculated threshold. You will also find a graph to check the integrity of the system (if some channel is missing or not working properly).

To process the data produced by the detector first decode the acquisition file with `sampa_decoder`. To generate the clusters and reconstruct events execute `clustering`

    ./clustering <pedestal_file.txt> <data_file.root>

If you have configured the zero suppression run, you can use:

    ./new_clustering <data_file.root>

Notice that this clustering is yet not optimized and works only for a specific 1-D geometry.

# Understanding the data structure