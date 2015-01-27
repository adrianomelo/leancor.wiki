# Fresh Setup

Create a directory to put your tests files.
```
mkdir ~/leancor-tests
cd ~/leancor-tests
```
These tests are based on a competition framework provided by Andreas Steigmiller (ORE 2014). Download his project and unzip to the directory `framework`.
```bash
wget https://github.com/andreas-steigmiller/ore-2014-competition-framework/archive/master.zip
unzip -x master
mv ore-2014-competition-framework-master/ framework
```

We use the dataset of the ORE 2014 Competition, which contains more than 15000 ontologies and 10 reasoners. Download the reasoners and put them into the folder `data/reasoners`. 
```
wget https://zenodo.org/record/11145/files/ore2014-reasoners.zip
unzip -x ore2014-reasoners.zip -d framework/
```

Download all ontologies used by the competition (1.7GB file) and put them into `data/ontologies/ore2014` directory.
```
wget https://zenodo.org/record/10791/files/ore2014_dataset.zip
unzip -x ore2014_dataset.zip
mkdir framework/ontologies
mv dataset/ framework/data/ontologies/ore2014
```

Download the queries file used by the competition. We'll need a script from this zip file.
```
wget https://zenodo.org/record/11133/files/ore2014-queries.zip
unzip -x ore2014-queries.zip -d framework/
```

Create a competition file. All values must be separated by tabs (i.e., by the character '	'). There are several competition at `data/competitions`, maybe it's better modify one of them to create your competition file. Use the name `custom-classification.dat`.
```
cd framework/
echo "CompetitionName	OWL Custom Classification
OutputPathName	custom-classification
Reasoners	chainsaw-linux	fact++-linux	hermit-linux	jfact-linux	konclude-linux	morehermit-linux	treasoner-linux	trowl-linux	leancor
QueryPathFilterString	classification/ore2014
QuerySortingFilePathString	RELATIVETOCOMPETITIONSDIRECTORY	custom-classification.filelist
StartingDateTime	2014-07-18T10:35:00.000+02:00
EndingDateTime	2014-07-18T17:35:00.000+02:00
AllowProcessingOnlyBetweenDateTimeInterval	TRUE
ExecutionTimeout	180000
ProcessingTimeout	150000
" > data/competitions/custom-classification.dat
```

Once we are using the dataset from the competition, we need to filter which ontologies will be present on our test. create a file with the selected ontologies and update the field `QuerySortingFilePathString` of the `.dat` competition file.
```
echo "spto.solanaceae-phenotype-ontology.3.owl.xml_functional.owl
2958d6b1-c072-4abe-a1ff-fc5d3a69bcdc_pathway.owl2_functional.owl
approximated_kb-owl-syntax-unraveled-depth-4-km-relevant-cardinalities-constant-classes-value-classes.ofn_functional.owl
" > data/competitions/custom-classification.filelist
```

# Setup a new Reasoner
If your reasoner is ready for the competition all you need to do is put it on `data/reasoners/` directory.

leanCoR can be added by cloning its repository to the `data/reasoners/` directory:
```
cd data/reasoners/
git clone https://github.com/adrianomelo/leancor.git
cd ../../
```

# Run a new competition file

First, make sure that all scripts can be executed.
```
chmod +x scripts/*
```

Once we are using a new competition file, delete all previous queries from other competitions.
```
rm -r data/queries/*
```

And, generate queries for the new competition. The first argument `data/competitions/custom-classification.filelist` is the list of ontologies of the competition to be used. `1000` is the upper limit of number of queries. `classification` is the desired reasoning task.
```
./scripts/create-ore2014-selected-queries.sh data/competitions/custom-classification.filelist 1000 classification
```

Now we are ready to ask each reasoner the output of each ontology of the dataset. Use the script `./scripts/evaluate-ore2014-competition.sh` and pass as argument the file with the description of the competition.
```
./scripts/evaluate-competition.sh data/competitions/custom-classification.dat
```

The first execution doesn't have the expected output for each ontology, so, we need to provide this results.
```
cp -r data/responses/competition-evaluations/custom-classification/new-expected-results/safe-majority-voting/* data/expectations/
```

And, finally, run the competition again to obtain the results of the competition.
```
./scripts/evaluate-competition.sh data/competitions/custom-classification.dat
```

Now you can see the results which are in the directory `data/responses/competition-evaluations/custom-classification/evaluation-results/`.
```
open data/responses/competition-evaluations/custom-classification/evaluation-results/Correctly-Processed-Count-Highchart.html
```

# Evaluate changes on a reasoner

We can use this framework to test improvements on a reasoner. All you need to do is delete all results of the reasoner,
```
rm -r data/responses/competition-evaluations/custom-classification/reasoners-responses/leancor/*
```

And run the competition again,
```
./scripts/evaluate-competition.sh data/competitions/custom-classification.dat
```