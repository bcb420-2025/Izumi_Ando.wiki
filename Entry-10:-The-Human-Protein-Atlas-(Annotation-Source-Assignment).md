### 1. What sort of data is it? What sort of information does it offer us?
* The Human Protein Atlas (HPA) maps human proteins to the cells, tissues, cancers and other biological categories they are expressed in. This mapping is done based on various data types such as immunohistochemistry protein expression, GTEx RNA expression etc. The data is organized in a way where we can get all mapping information about a protein/gene and its supporting evidence in a file, or vice versa, all proteins mapped to a given biological structure based on a single type of data. The organization of the data is best described on [HPA download tables](https://www.proteinatlas.org/about/download).

### 2. When and where was it published? Was it published?
* There are two main publications for the HPA, the original paper in 2005 and another in 2015. The APA formatted acitations for both publications are below, in order.

Uhlén, M., Björling, E., Agaton, C., Szigyarto, C. A., Amini, B., Andersen, E., Andersson, A. C., Angelidou, P., Asplund, A., Asplund, C., Berglund, L., Bergström, K., Brumer, H., Cerjan, D., Ekström, M., Elobeid, A., Eriksson, C., Fagerberg, L., Falk, R., Fall, J., … Pontén, F. (2005). A human protein atlas for normal and cancer tissues based on antibody proteomics. Molecular & cellular proteomics : MCP, 4(12), 1920–1932. https://doi.org/10.1074/mcp.M500279-MCP200

Uhlén, M., Fagerberg, L., Hallström, B. M., Lindskog, C., Oksvold, P., Mardinoglu, A., Sivertsson, Å., Kampf, C., Sjöstedt, E., Asplund, A., Olsson, I., Edlund, K., Lundberg, E., Navani, S., Szigyarto, C. A., Odeberg, J., Djureinovic, D., Takanen, J. O., Hober, S., Alm, T., … Pontén, F. (2015). Proteomics. Tissue-based map of the human proteome. Science (New York, N.Y.), 347(6220), 1260419. https://doi.org/10.1126/science.1260419

### 3. Is this annotation set updated regularly or is it a static source?
* The data in the HPA is updated once or twice a year with new data ([FAQ answer](https://www.proteinatlas.org/about/help#:~:text=We%20usually%20release%20new%20data,there%20are%20any%20unpublished%20results.)).

### 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
* Page with download links: https://www.proteinatlas.org/about/download
* The full dataset can be downloaded manually from the download page but subsets of the dataset can be downloaded programatically following the guide on this page: https://www.proteinatlas.org/about/help/dataaccess

### 5. How is the data formatted and released? Does it exist in some sort of standard file format?
* Single entry annotation files (by gene/protein) are downloadable in XML, RDF (trig), TSV or JSON formats.
* Bigger datasets are downloadable in zipped tsv files. These datasets are separated by data type (ex: immunohistochemistry protein expression, GTEx RNA expression etc) by source category (ex: tissue, cancer, cell type, brain etc).

### 6. What identifiers are associated with these annotations?
* Genes 🧬: NCBI Gene IDs, Ensembl IDs
* Transcripts 📃: Ensembl IDs
* Proteins 💪🏼: UniProt/SwissProt
* Protein Structure 💠: I think this is HPA's naming system but it looks like the Ensembl ID for proteins + versioning
* Anatomy/organ 🫀: UBERON Ontology
* Cancer 🤕: there does not seem to be any, just a regular name (ex: "Liver Hepatocellular Carcinoma (TCGA)")
* Antibodies 💉: HPA identifier system