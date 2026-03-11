# Liberty Deployment Demo
This project is to learn how to deploy an java ear to file an on-prem Liberty server, using Harness.


# Setup
- The Liberty server is running on a VM, named 'liberty1.lan'.
- A harness delegate is installed on a docker container, running on docker-apps.lan.
- The ear file should be built using github actions.
- Harness should be able to download the ear from github and deploy it to the Liberty server.
- 
