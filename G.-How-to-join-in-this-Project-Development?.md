## Installation Instructions

### 1. Install Git
- Go to the official Git website (`https://git-scm.com/downloads`) and download the Git x64 installer for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

![image](https://user-images.githubusercontent.com/123031431/227075335-8aa71c46-489d-480d-bab9-7d496b73d630.png)


### 2. Install Python
- Go to the official Python website (`https://www.python.org/downloads/`) and download the latest version of Python 3.x for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

### 3. Install Microsoft Visual C++
- Go to the official Microsoft Visual C++ website (`https://visualstudio.microsoft.com/downloads/`) and download the Visual Studio installer. 
- Once the installer is downloaded, run it and select the "Desktop development with C++" workload.

### 4. Install Node.js
- Go to the official Node.js website (`https://nodejs.org/en/download/`) and download the Node.js installer for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

### 5. Install Docker
- Go to the official Docker website (`https://docs.docker.com/get-docker/`) and download the Docker installer for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

### 6. Clone the GitHub repository
- Open a terminal window and navigate to the directory where you want to clone the repository. 
- Run the following command to clone the repository: 

git clone https://github.com/username/repository-name.git

Replace `username` with the GitHub username of the repository owner and `repository-name` with the name of the repository.

### 7. Open the project in PyCharm
- Open PyCharm Community Edition and select "Open" from the "File" menu. 
- Navigate to the directory where you cloned the repository and select the project folder.

### 8. Install project dependencies
- In PyCharm, open the terminal window and navigate to the project directory. 
- Run the following command to install the project dependencies: 

pip install -r requirements.txt

### 9. Build and run the Docker container
- In PyCharm, open the terminal window and navigate to the project directory. 
- Run the following command to build the Docker container: 

docker build -t project-name .

Replace `project-name` with the name of the project.
- Once the container is built, run the following command to start the container: 

docker run -p 8000:8000 project-name

Replace `project-name` with the name of the project.

### 10. Access the web application
- Open a web browser and go to `http://localhost:8000` to access the web application.