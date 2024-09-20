# Data decoder

The data processing chain starts with `sampa_decoder`. Use it to process _.raw_ files into _.root_ TTres:

    ./sampa_decoder file.raw

To create the pedestal files to configure zero suppression runs use the following command:

    ./create_pedestal file_with_baselines.root

In the future this feature may be automated :tired_face: :neutral_face:

You will find that along with a text file containing the pedestal information, a graph and a small calculation to check integrity was made. 

To process the data produced by the detector first decode the acquisition file with `sampa_decoder`. To generate the clusters and reconstruct events execute `clustering`

    ./clustering <pedestal_file.txt> <data_file.root>

# Understanding the data structure