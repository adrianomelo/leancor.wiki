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
