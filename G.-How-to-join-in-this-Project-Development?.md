## Installation Instructions

### 1. Install Git
- Go to the official Git website (`https://git-scm.com/downloads`) and download the Git x64 installer for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

![image](https://user-images.githubusercontent.com/123031431/227075335-8aa71c46-489d-480d-bab9-7d496b73d630.png)
![image](https://user-images.githubusercontent.com/123031431/227075645-191d945b-5ccc-4f83-a572-78ae222045a2.png)
![image](https://user-images.githubusercontent.com/123031431/227075663-20f1e3d6-f924-4a54-8b7e-e1c1424fa4c7.png)
![image](https://user-images.githubusercontent.com/123031431/227075692-46816582-f146-4681-abd1-e307ad42e6e5.png)
![image](https://user-images.githubusercontent.com/123031431/227075723-61925131-36d0-4235-afed-aaf13e1c3664.png)
![image](https://user-images.githubusercontent.com/123031431/227075746-f0424eb0-73af-4daa-a9b2-493db7fed56b.png)
![image](https://user-images.githubusercontent.com/123031431/227075774-7a21e11a-de8b-4290-b47f-2d638c26d4bd.png)
![image](https://user-images.githubusercontent.com/123031431/227075792-ccc941de-43c3-429d-b6f8-6b66a7877acc.png)
![image](https://user-images.githubusercontent.com/123031431/227075814-2d6feab2-ba6c-4c1d-abb7-5cc8c36529dd.png)
![image](https://user-images.githubusercontent.com/123031431/227075849-cdb62219-dedf-4977-b418-79e6a512055f.png)
![image](https://user-images.githubusercontent.com/123031431/227075909-15f22dc1-2105-4da3-bcf0-7d3afd76652f.png)
![image](https://user-images.githubusercontent.com/123031431/227075984-dcc797f6-cf5f-4a4c-96c5-7252fcb3e5ec.png)

### 2. Create SSH Public Key with Git Bash

- Run the following command to create OPENSSH Public Key (retrieve id_rsa.pub in (C:\Users\[Username]\.ssh\id_rsa.pub)

**ssh-keygen -o**

![image](https://user-images.githubusercontent.com/123031431/227079711-e892fe12-6536-4992-9a11-2df441599dd7.png)

### 3. Install Python
- Go to the official Python website (`https://www.python.org/downloads/`) and download the latest version of Python 3.x for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

### 4. Install Node.js
- Go to the official Node.js website (`https://nodejs.org/en/download/`) and download the Node.js installer for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.

### 5. Install Docker
- Go to the official Docker website (`https://docs.docker.com/get-docker/`) and download the Docker installer for your operating system. 
- Once the installer is downloaded, run it and follow the installation instructions.
- Login to your Docker Hub Account

### 6. Login to GitHub and contact developer (cyl4@njit.edu) to add as part of contributor 

### 7. Add SSH Key into your GitHub 

"https://github.com/settings/keys"

![image](https://user-images.githubusercontent.com/123031431/227079571-a0999e71-64cf-4a2a-bfa4-941c9d678963.png)


### 8. Clone the GitHub repository
- Open a terminal window and navigate to the directory where you want to clone the repository. 
- Run the following command to clone the repository: 

git clone https://github.com/username/repository-name.git

Replace `username` with the GitHub username of the repository owner and `repository-name` with the name of the repository.

### 9. Open the project in PyCharm
- Open PyCharm Community Edition and select "Open" from the "File" menu. 
- Navigate to the directory where you cloned the repository and select the project folder.

![image](https://user-images.githubusercontent.com/123031431/227079871-b45c3182-5442-4ff3-8c6c-9ca1af8a6998.png)

### 10. Install project dependencies
- In PyCharm, open the terminal window and navigate to the project directory. 
- Run the following command to install the project dependencies: 

pip install -r requirements.txt

### 11. Build and run the Docker container
- In PyCharm, open the terminal window and navigate to the project directory. 
- Run the following command to build the Docker container: 

docker build -t project-name .

Replace `project-name` with the name of the project.
- Once the container is built, run the following command to start the container: 

docker run -p 8000:8000 project-name

Replace `project-name` with the name of the project.

### 12. Access the web application
- Open a web browser and go to `http://localhost:8000` to access the web application.