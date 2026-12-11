## Fault 1: Error in mgmt_port function definition in linkwatch.py
Symptom: test_port_of_device_3 function in test_linkwatch.py failed. mgmt_port(3) Returns 10903 instead of 9193 

Cause: SEED being multiplied by 100 instead of 10 in mgmt_port function definition which did not match documented formula 

Fix: Changed 100 to 10 in mgmt_port function definition in linkwatch.py

Prevent: Ensure calculations match documented formulas before pushing to main

## Fault 2: Error in parse_line function definition in linkwatch.py

Symptom: test_parse_line function in test_linkwatch.py failed. 'device' is mapped to 'up' instead of 'sw-core-01'

Cause: "device" mapped to parts[2] instead of parts[1] in parse_line function definition 

Fix: Changed "device": parts[2] to "device": parts[1] in linkwatch.py

Prevent: Verify list indexes correspond to correct dictionary keys before pushing to main
 
## Fault 3: Error in handle function definition in server.py

Symptom: test_unknown_path function in test_server failed. server.handle("/nothing-here", "") should return status code 404 not 200

Cause: handle function in server.py returns 200 instead of 404 if other conditionals were not met 

Fix: Edited handle function in server.py to return 404 instead of 200 if other conditionals were not satisfied 

Prevent: Ensure HTTP status codes correspond to the expected outcome of each request before pushing to main

## Fault 4: Docker image mismatch in ci.yml GitHub Actions workflow file

Symptom: Docker image built successfully but run step failed

Cause: Docker image tag specified in docker run was different than the one used in docker build

Fix: Modified image tag used in docker run from bytown-linkwatch:latest to bytown-linkwatch:seed-$SEED in ci.yml to match the image used in docker build

Prevent: Ensure docker images are consistent throughout the build and run process

## Fault 5: Incorrect context used for docker image in compose.yaml

Symptom: Building docker image using compose.yaml would fail

Cause: context in compose.yaml specified ./app which does not exist in our directory. 

Fix: Replaced context: ./app with context: . inside compose.yaml 

Prevent: Verify that the build context points to the correct directory. Test Docker Compose builds instead of solely relying on GitHub Actions.

## Fault 6: Incorrect path used used to execute pytest in Jenskinsfile

Symptom: Jenkinsfile test stage may fail due to pytest not being found 

Cause: Pytest was installed in the virtual environment but the test stage in Jenkinsfile did not specify that full path

Fix: Fully specified correct path (.venv/bin/pytestfor) pytest in the test stage in Jenkinsfile 

Prevent: Ensure virtual environemnt tools are referenced properly in CI pipelines

## Fault 7: Dockerfile never copied data directory into image

Symptom: Application cannot find log file at runtime

Cause: Dockerfile only copies 2 python scripts to the image

Fix: Add another COPY insruction to ensure data directory is copied into the image 

Prevent: Ensure all required files are in the docker image

## Fault 8: Write settings task in playbook site.yml specified wrong source file

Symptom: Playbook would fail when trying to srite the settings file

Cause: Source file specified does not exist

Fix: Replaced source file bytown.enc.j2 with linkwatch.env.j2 in Write settings task in playbook site.yml

Prevent: Ensure referenced files exist and that their filenames match what is required
