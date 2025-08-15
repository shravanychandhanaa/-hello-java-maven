# Jenkins Maven Build Project

## Project Overview
This project demonstrates how to set up a Jenkins job to build a Maven Java project without using GitHub. The project files (pom.xml and src folder) are copied directly into the Jenkins container.

---

## Folder Structure
```
project-root/
│
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── (Java source files)
├── screenshots/
└── README.md
```

---

## Steps

### Step 1: Install Docker
- Install Docker on your local system.

### Step 2: Run Jenkins in Docker
```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts
```

### Step 3: Get Jenkins Initial Admin Password
```bash
docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### Step 4: Setup Jenkins
- Open `http://localhost:8080` in your browser.
- Enter the admin password and install suggested plugins.

### Step 5: Copy Project Files into Jenkins Container
```bash
docker exec jenkins ls /var/jenkins_home/workspace
docker cp pom.xml jenkins:/var/jenkins_home/workspace/hello-java-maven/
docker cp src jenkins:/var/jenkins_home/workspace/hello-java-maven/
```

### Step 6: Install Maven in Jenkins
- Go to `Manage Jenkins` → `Global Tool Configuration` → `Maven`.
- Add a Maven installation and let Jenkins install it automatically.

### Step 7: Create a Freestyle Job
- Name: `hello-java-maven`
- Build: `Invoke top-level Maven targets` → `Goals: clean package`

### Step 8: Build the Project
- Click `Build Now`.

### Step 9: Verify Build Artifacts
- Check the `target/` folder in the Jenkins workspace for the generated `.jar` file.

---

## Notes
- No GitHub repository is used in this setup.
- Files are copied directly using `docker cp`.
- Maven is installed via Jenkins dashboard, not manually in the container.
