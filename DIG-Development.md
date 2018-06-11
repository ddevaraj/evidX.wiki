The ultimate purpose of this work is to build a functional tool that can be used by researchers, biocurators, and scientists who work in the area of molecular interactions. 
 
We have set up a server called `idigbio.isi.edu` where we will be setting up a DIG repository using their `MyDIG` implementation based on Docker. Gully has been working with Amandeep to set this up and should provide us with a nice public-facing demo. This is the purpose of this part of the work: to have a functional system *that we can play with* so that the experimental research work can resolve to a practical application. 

# Development 

The DIG 'Extract/Transform/Load' tool is the starting element of the pipeline: 

* https://github.com/usc-isi-i2/dig-etl-engine

As a starting point, follow [the instructions for developing a MyDig installation for a museum application](https://github.com/usc-isi-i2/dig-etl-engine/blob/master/docs/index.md). 

# A DIG for evidence nanopublications with embedded entities for the INTACT data set

We broadly consider 'nanopublications' to be structured fragments of scientific content referring to a single experiment in some semantic representation provenance. We do not necessarily conform to the nanopublication ontology. 

We have converted the collection of open access papers from INTACT into a JSON-Lines format where each `figure-caption` or `evidence-fragment` is a BioCPassage with entity-based annotations. This is something that we should be able to load into DIG. The file is located here: 

> `colo-vm17.isi.edu:/lfs1/evidX/data/corpora/intact/oa/bioc_evidfrgs2_ner_fixed.jsonl.tar.gz`

Here's one example evidence fragment: 

```
10087260__f3b__evidence-fragment:	{"offset":23544,"text":"Finally, the amount of Fox3p that coimmunoprecipitates with Pex7p drastically increases in mutants with an import defect for PTS2 proteins (pex17Delta, pex13Delta, pex14Delta, and pex5Delta/pex14Delta) relative to the strains unaffected in this pathway (wild-type and pex5Delta). Since the total amount of both proteins is similar in all strains (Fig. 3 B), it seems unlikely that the observed Pex7p/Fox3p complex has formed in vitro after cell disruption. A simple explanation for this may be that the high cytosolic concentration of thiolase in the import mutants results in greater occupation of the PTS2 receptor.\nTo exclude the possibility of nonspecific coprecipitation of proteins, we checked the precipitates for the presence of peroxisomal membrane proteins Pex11p (Erdmann and Blobel, 1995; Marshall et al., 1995) and Pmp35p (putative peroxisomal ATP-transporter; Erdmann, R., unpublished observations). These proteins were not detected in any of the samples, indicating the specificity of the observed interactions (data not shown).","infons":{"type":"evidence-fragment","value":"f3b"},"annotations":[{"id":"494","text":"Fox3p","infons":{"type":"entity","value":"protein"},"locations":[{"offset":23,"length":5}]},{"id":"495","text":"Pex7p","infons":{"type":"entity","value":"protein"},"locations":[{"offset":60,"length":5}]},{"id":"496","text":"PTS2","infons":{"type":"entity","value":"protein"},"locations":[{"offset":125,"length":4}]},{"id":"497","text":"pex17Delta","infons":{"type":"entity","value":"protein"},"locations":[{"offset":140,"length":10}]},{"id":"498","text":"pex13Delta","infons":{"type":"entity","value":"protein"},"locations":[{"offset":152,"length":10}]},{"id":"499","text":"pex14Delta","infons":{"type":"entity","value":"protein"},"locations":[{"offset":164,"length":10}]},{"id":"500","text":"pex5Delta/pex14Delta","infons":{"type":"entity","value":"protein"},"locations":[{"offset":180,"length":20}]},{"id":"501","text":"pex5Delta","infons":{"type":"entity","value":"protein"},"locations":[{"offset":268,"length":9}]},{"id":"502","text":"Pex7p/Fox3p","infons":{"type":"entity","value":"protein"},"locations":[{"offset":394,"length":11}]},{"id":"503","text":"thiolase","infons":{"type":"entity","value":"Uniprot:P27796"},"locations":[{"offset":535,"length":8}]},{"id":"505","text":"peroxisomal membrane","infons":{"type":"entity","value":"subcellular"},"locations":[{"offset":737,"length":20}]},{"id":"506","text":"Pex11p","infons":{"type":"entity","value":"protein"},"locations":[{"offset":767,"length":6}]},{"id":"507","text":"Pmp35p","infons":{"type":"entity","value":"protein"},"locations":[{"offset":828,"length":6}]},{"id":"508","text":"ATP-transporter","infons":{"type":"entity","value":"protein"},"locations":[{"offset":857,"length":15}]}],"document":{"id":"10087260","infons":{"relative-source-path":"10087260.txt","pmc":"2150583","pmid":"10087260","type":"formatting","value":"article-id"}}}
```

# DIG Implementation

The complete hands-on for DIG is found in https://github.com/usc-isi-i2/dig-etl-engine

An overview of steps followed to install DIG in laptop: 

Install DIG and do the initial setup for the museum database 
    
    https://github.com/usc-isi-i2/dig-etl-engine/blob/master/docs/index.md

##### Advanced tutorial - events database 

    https://github.com/usc-isi-i2/dig-etl-engine/blob/master/docs/advanced.md

Every JSON file needs attribute as mentioned in the DIG user guide. If a few attributes are missing in the JSON file to be ingested, add those attributes. Here we modify existing bioC data to add the missing attributes using a script (addAtrributes.py). An additional ETK file is defined to map the attributes defined in JSON to the fields to be populated in DIG.

Ingest data and create the knowledge graph. Click on the DIG UI and search for the term required.

## DIG Installation on idigbio

Once you have access to the idigbio server, login with your credentials. 

Check if docker is installed on the server. If docker is not installed on the server, install Docker and Docker Compose.

  https://docs.docker.com/install/ 

At the root, create a folder where you want the project to reside.

Clone the repository
  
    git clone https://github.com/usc-isi-i2/dig-etl-engine.git

myDIG stores files on the system. A `.env` file has to be created to provide information about location where the files have to be stored. 

    cp ./dig-etl-engine/.env.example ./dig-etl-engine/.env

`.env` file has to be modified as follows:
```
COMPOSE_PROJECT_NAME=evidex
DIG_PROJECTS_DIR_PATH=/evidex/mydig-projects
DOMAIN=idigbio.isi.edu
PORT=80
NUM_ETK_PROCESSES=4
KAFKA_NUM_PARTITIONS=4
DIG_AUTH_USER=evidex
DIG_AUTH_PASSWORD=evidex123 
```

If you are working on Linux, additional steps have to be done:
```
chmod 666 logstash/sandbox/settings/logstash.yml
sysctl -w vm.max_map_count=262144

# replace <DIG_PROJECTS_DIR_PATH> to you own project path
mkdir -p <DIG_PROJECTS_DIR_PATH>/.es/data
chown -R 1000:1000 <DIG_PROJECTS_DIR_PATH>/.es
```  
    
> Docker commands acquire high privilege in some of the OS, add `sudo` before them.

To run myDIG: 

    ./engine.sh up
  
To stop myDIG:
	
    ./engine.sh stop
    
To drop all the containers in myDIG, run
	
    ./engine.sh drop
    
Once the installation is done, visit the page 

    http://idigbio.isi.edu/mydig/ui/ 
   
> The authentication credentials are as given in the .env file.
