# Prerequisites (Mac instructions)
## Owltools
* Install owltools: [https://github.com/owlcollab/owltools/wiki/Install-OWLTools](https://github.com/owlcollab/owltools/wiki/Install-OWLTools)

### Easy way: download those 2 files 
- [http://build.berkeleybop.org/userContent/owltools/owltools](http://build.berkeleybop.org/userContent/owltools/owltools)
- [http://build.berkeleybop.org/userContent/owltools/owltools-runner-all.jar ](http://build.berkeleybop.org/userContent/owltools/owltools-runner-all.jar)
- _Note from mal:I did not test it but should work_


* Copy the files in the following directory: /usr/local/bin
- command: cp file1 /usr/local/bin/file1 
- replace file 1 by the name of the file you want to copy

### Hard way: building from sources
- Clone the Github repo:
- Command: git clone https://github.com/owlcollab/owltools.git 
    - Go to the OWLTools-Parent directory:
      - Command: cd owltools/OWLTools-Parent
* Build from sources (takes time)
    - Command: mvn clean install
    - Copy the file in the following directory: /usr/local/bin
    - command: cp owltools/OWLTools-Runner/bin/owltools /usr/local/bin/owltools
    - Oort is also needed during the release process (but that might change soon)

* Copy the file in the following directory: /usr/local/bin
    - command: cp owltools/ OWLTools-Oort/bin/ ontology-release-runner /usr/local/bin/ontology-release-runner

*  Robot (for the TO Release, not sure this is needed for PO, although the tool jar is downloaded each time you run the Makefile)
    - https://github.com/ontodev/robot 
   * Download those 2 files (for Mac only)
     - https://build.berkeleybop.org/job/robot/lastSuccessfulBuild/artifact/bin/robot.jar
     - https://build.berkeleybop.org/job/robot/lastSuccessfulBuild/artifact/bin/robot

* Copy the files in the following directory: /usr/local/bin/
    - Command: cp file1 /usr/local/bin/file1 

### Maven: follow the instructions on the maven website or use Homebrew
    - Command (homebrew): brew install maven
    - wget: use homebrew
    - command: brew install wget

### Homebrew
* Follow the instructions on this webpage: 
* Works for El Capitan (which as believe is your Mac OS version)
- https://coolestguidesontheplanet.com/installing-homebrew-on-os-x-el-capitan-10-11-package-manager-for-unix-apps/
- requires xcode

* Run the make file using the command: 
- make –f Makefile
- note:  You need internet access for that

## Push the result to GitHub : po.obo and po.owl are updated (also other files)

## Create a new release on GitHub (tab Release): [https://github.com/Planteome/plant-ontology/releases](https://github.com/Planteome/plant-ontology/releases)

