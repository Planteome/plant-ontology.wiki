* Navigate to the plant-ontology repository on your local machine (you will need internet access)

* You should only attempt to make a release AFTER the edit version is committed and pushed, and the Travis build passes.

* Optional, but advised: Create a new branch in the GitHub repository for the release

* Run the make file using the command: 'make all'

* This generates the derived release files such as po.owl and po.obo. The version IRI will be added.

* Commit and push these files.  If in a release branch, create pull request for review

* Once Release branch is reviewed, approved and merged go to:  * https://github.com/Planteome/plant-ontology/releases and click on "Draft new release"



* # Travis Continuous Integration System

Check the build status here: [![Build Status] 
(https://travis-ci.org/Planteome/to.svg?branch=master)](https://travis-ci.org/Planteome/plant-ontology)

* Push the result to the Release branch on GitHub : po.obo and po.owl are updated (also other files)

* Create a new release on GitHub (tab Release): [https://github.com/Planteome/plant-ontology/releases](https://github.com/Planteome/plant-ontology/releases)

* The value of the "Tag version" field MUST be vYYYY-MM-DD

* The initial lowercase "v" is REQUIRED. The YYYY-MM-DD *must* match what is in the version IRI of the derived po.owl (data-version in
po.obo).

* Release title should be YYYY-MM-DD, optionally followed by a title (e.g. "January release")

* Then click "publish release"

* IMPORTANT: NO MORE THAN ONE RELEASE PER DAY (or tags will conflict)
