(Note: These are the features not currently enumerated in open issues.)

1. Make a python app for auto sync the workspace to git
1. Debug statements for kasm vnc server / client to track the data exchange signals / VNC frame refresh rate
1. Workspace applications
   1. File server (or increase file upload size in Jupyter Notebook) - [filestash](https://www.filestash.app/), [filebrowser](https://filebrowser.org/)
   1. VSCode extensions (VSIX): CoPilot
   1. gitlab-runner
1. Port all compose files to Kubernetes
1. Service registry for default services and DTs
    1. ml-workspace uses port access feature of ml-workspace to provide access to different DT Runners running in user workspace.
1. Lightweight image (based on kasm core images)
1. Migrate to portainer and free container engines
1. Check the functional of these tools in the new container are: [Prosys OPC-UA server](https://www.prosysopc.com/opcua/apps/JavaServer/dist/5.4.6-148/prosys-opc-ua-simulation-server-linux-x64-5.4.6-148.sh), GNU Octave 8.4
1. If keycloak proves time consuming for e2e tests, create skeleton OAuth server (using authentik) or Dex for setting up authentication server to be used for 1) tests and 2) simpler local installation scenarios.

1. ~Publish docker image from Github Actions~
