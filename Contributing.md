# Setup
## Installation of Docker
Every developpement is made in a Docker container called `devcontainer`. So you need to download docker:
- Installation on Linux : https://docs.docker.com/engine/install/

In a terminal you can check if docker is working with : 
```bash
docker ps
```
You should see output like this:
```bash
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

If you see this, Docker is installed correctly.

## Working with VSCode
This project uses the **VSCode Remote - Containers** extension:
- Install the extension: [ms-vscode-remote.remote-containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## Clone the project
Clone the project (including submodules):
```bash
git clone --recurse-submodules https://github.com/BaptisteOlympio/pie-eye-tracking.git
```

Now everything is setup to start working.

# Contributing
## Step 1: Pick an issue
Pick an issue.

## Step 2: Create your branch
Create your branch : 
```bash
git checkout -b [name of the branch]
```
**Tip**: Name your branch based on the issue (e.g., fix-login-bug or add-docs).

## Step 3: Start a devcontainer. 
Each issue is linked to a specific `devcontainer` for a service.
To open the devcontainer:
- Open the command palette in VSCode: Ctrl + Shift + P
- Search for: Dev Containers: Reopen in Container
- The container will start, and you can begin development.




