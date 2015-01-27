# Fresh Setup

* Create a directory to put your tests files
```
mkdir ~/leancor-tests
cd ~/leancor-tests
```

* Download ore-2014-competition-framework
```sh
wget https://github.com/andreas-steigmiller/ore-2014-competition-framework/archive/master.zip
unzip -x master
mv ore-2014-competition-framework-master/ framework
```

* Download competition files
```
wget https://zenodo.org/record/11145/files/ore2014-reasoners.zip
unzip -x ore2014-reasoners.zip -d framework/
wget https://zenodo.org/record/10791/files/ore2014_dataset.zip
unzip -x ore2014_dataset.zip
```

* Setup ontologies
```
mkdir framework/ontologies
mv dataset/ framework/ontologies/ore2014
```

* Create a competition file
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

* Add a file with a list of ontologies
```
echo "spto.solanaceae-phenotype-ontology.3.owl.xml_functional.owl
2958d6b1-c072-4abe-a1ff-fc5d3a69bcdc_pathway.owl2_functional.owl
approximated_kb-owl-syntax-unraveled-depth-4-km-relevant-cardinalities-constant-classes-value-classes.ofn_functional.owl
" > data/competitions/custom-classification.filelist
```