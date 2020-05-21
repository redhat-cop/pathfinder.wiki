## Overview
By default Pathfinder ships with a default set of 20+ questions. These questions are static and cannot be changed or replaced.
However it is possible to add extra questions to the assessment survey in conjunction with the standard questions.


## Configuration

1. Users need to create a custom question file and mount it into the pathfinder-server pod. A JSON schema is used to validate the structure and contents of the JSON in the file. This schema can be found @ _pathfinder-server/src/main/resources/questions/question-schema.json_ . An example file can be found at src/test/resources/test-data/custom-question-data-1page-2-valid.json

2. In the Pathfinder Server deployment config set the environment variable _CUSTOM_QUESTIONS_ to point to the file. 
e.g. CUSTOM_QUESTIONS:/tmp/questions/custom-question-data-1page-2-valid.json

3. To pick up the new questions the Pathfinder-server pod will have to be restarted.

4. To revert back to the out of the box set of questions just unset the _CUSTOM_QUESTIONS_ in the DeploymentConfig or unmount the volume with the question file.

### OpenShift CLI commands
$ pwd
~/pathfinder/pathfinder-server 

* $ oc create cm customquestions --from-file=src/main/resources/questions/custom-questions-example.json

* $ oc set volumes dc/pathfinder-server --add -t configmap --name=customquestionsfile -m /tmp/questions --configmap-name=customquestions 

* $ oc set env dc/pathfinder-server CUSTOM_QUESTIONS=/tmp/questions/custom-questions-example.json

## Processing

* The custom questions file is loaded and processed at startup. 
* If the custom questions file is structured incorrectly or invalid then the questions will be ignored and the assessment survey will just present the default questions.

## Current functionality

* All questions are mandatory and cannot be skipped.
* All questions are in the default list format, no other question types are supported at this stage
* Additional subsequent processing around the custom questions isn't possible at this stage.

