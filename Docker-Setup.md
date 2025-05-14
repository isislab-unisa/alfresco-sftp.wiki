![Static Badge](https://img.shields.io/badge/alfresco--sftp-%235062B7?style=for-the-badge)
![Deployment Badge](https://img.shields.io/badge/Deployment-yellow?style=for-the-badge&logo=docker&logoColor=white&labelColor=black)

## Overview
A guide to setting up and using alfresco-sftp in a **Docker** environment.

> [!NOTE]
> Approach recommended for the **production environment**.

## Prerequisites
Ensure you have the following installed on your machine:
- [Docker](https://docs.docker.com/engine/)
- [Docker Desktop](https://docs.docker.com/desktop/) *(optional for GUI-based management)*

Ensure Docker is running, and you have the correct permissions to use it (e.g., part of the `docker` group on Linux).

## Steps
1. Clone the [alfresco-sftp repository](https://github.com/isislab-unisa/alfresco-sftp) to your machine.

   ```sh
   git clone https://github.com/isislab-unisa/alfresco-sftp.git
   ```

2. Build the Docker image:
    ```sh
    docker build -t alfresco-sftp .
    ```

3. Run the Docker container:
    ```sh
    docker run -p 3000:3000 alfresco-sftp
    ```

4. The application will be served on the port `3000`.