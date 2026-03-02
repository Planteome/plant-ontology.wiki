Mac instructions

## Owltools
* Install owltools: [https://github.com/owlcollab/owltools/wiki/Install-OWLTools](https://github.com/owlcollab/owltools/wiki/Install-OWLTools)

* Easy way: download those 2 files:
 - [http://build.berkeleybop.org/userContent/owltools/owltools](http://build.berkeleybop.org/userContent/owltools/owltools)
 - [http://build.berkeleybop.org/userContent/owltools/owltools-runner-all.jar ](http://build.berkeleybop.org/userContent/owltools/owltools-runner-all.jar)

* Copy the files in the following directory: /usr/local/bin
 - command: cp file1 /usr/local/bin/file1 
 - replace file 1 by the name of the file you want to copy

* Copy the file in the following directory: /usr/local/bin
 - command: cp owltools/OWLTools-Oort/bin/ontology-release-runner /usr/local/bin/ontology-release-runner

* Hard way: building from sources
1. Clone the Github repo:
- Command: git clone https://github.com/owlcollab/owltools.git 
2. - Go to the OWLTools-Parent directory:
- Command: cd owltools/OWLTools-Parent
3. Build from sources (take time)
- Command: mvn clean install
4. Copy the file in the following directory: /usr/local/bin
- command: cp owltools/OWLTools-Runner/bin/owltools /usr/local/bin/owltools

5. Oort is also needed during the release process (but that might change soon)
- Copy the file in the following directory: /usr/local/bin
- command: cp owltools/ OWLTools-Oort/bin/ ontology-release-runner /usr/local/bin/ontology-release-runner



