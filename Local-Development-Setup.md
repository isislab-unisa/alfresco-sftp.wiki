![Static Badge](https://img.shields.io/badge/alfresco--sftp-%235062B7?style=for-the-badge)
![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Overview
A guide to setting up and using alfresco-sftp in a **local** environment.

> [!NOTE]
> Approach recommended for the **developement environment**.

## IDE Compatibility
VM Lab development works with [Visual Studio Code](https://code.visualstudio.com/) and other IDEs.


## Prerequisites
Ensure you have the [latest version of Node.js LTS](https://nodejs.org/en/download) installed on your machine.


## Steps

1. Clone the [alfresco-sftp repository](https://github.com/isislab-unisa/vm-lab) to your machine.

    ```sh
    git clone https://github.com/isislab-unisa/alfresco-sftp.git
    ```

2. Install the dependencies:

    ```sh
    npm install
    ```

3. Edit the `config.json` file if you need to change the default server port or other settings. 

    ```json
    {
        "port": 3000
    }
    ```

## Starting the server

You can start the server by typing this in the terminal:

```sh
npm run startserver
```

