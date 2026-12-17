# SecondIA

SecondIA is a Java 17 Maven application with JUnit 5 tests. A single Jenkins pipeline builds and tests the project, submits analysis to SonarQube, builds a Docker image, and pushes it to Docker Hub.

## Project structure

```text
SecondIA/
├── src/
│   ├── main/java/App.java
│   └── test/java/AppTest.java
├── pom.xml
├── Dockerfile
├── Jenkinsfile
├── .gitignore
└── README.md
```

## Run locally

Requirements: JDK 17 and Maven.

```cmd
mvn clean verify
java -jar target/secondia.jar
```

## Jenkins configuration required

Configure these global tools in **Manage Jenkins > Tools**:

- JDK installation name: `JDK17` (JDK 17)
- Maven installation name: `Maven3`

Install the Jenkins plugins: Git, Pipeline, Pipeline Stage View, SonarQube Scanner for Jenkins, Credentials Binding, and JUnit.

### SonarQube

1. Start SonarQube and open `http://localhost:9000`.
2. Create a project named `SecondIA` with project key `secondia`.
3. Generate a SonarQube token.
4. In Jenkins, add the token as **Secret text**, credential ID `sonar-token`.
5. In **Manage Jenkins > System > SonarQube servers**, add a server named `SonarQube`, URL `http://localhost:9000`, and select credential `sonar-token`.

Important: if Jenkins runs inside a container or on another machine, `localhost` may not point to the computer running SonarQube. Configure a network-reachable SonarQube URL in that case.

### Docker Hub

1. Create a Docker Hub repository named `secondia` under account `v1gneshh`.
2. Create a Docker Hub access token.
3. In Jenkins Credentials, add **Username with password**:
   - ID: `dockerhub-credentials`
   - Username: your Docker Hub username (`v1gneshh`)
   - Password: your Docker Hub access token

The pipeline pushes `v1gneshh/secondia:latest`.

## Create the Jenkins pipeline job

1. In Jenkins, select **New Item**.
2. Name the job `SecondIA`.
3. Select **Pipeline**.
4. Under Pipeline, select **Pipeline script from SCM**.
5. SCM: Git.
6. Repository URL: `https://github.com/v1gneshh/SecondIA.git`
7. Branch: `*/main`.
8. Script Path: `Jenkinsfile`.
9. Save and select **Build Now**.

The pipeline stages are Checkout, Maven Build and Tests, SonarQube Analysis, Docker Build, and Push to Docker Hub.

## Run the Docker image

After a successful pipeline:

```cmd
docker pull v1gneshh/secondia:latest
docker run --rm v1gneshh/secondia:latest
```

Expected application output:

```text
Area of Circle = 78.5
Area of Square = 16.0
```

## Push this project to GitHub

Extract the ZIP, open CMD in the extracted `SecondIA` folder, and run:

```cmd
git init
git branch -M main
git remote add origin https://github.com/v1gneshh/SecondIA.git
git add .
git commit -m "Add SecondIA Maven Jenkins Docker SonarQube project"
git push -u origin main
```

If the repository already contains commits, first clone it and copy these project files into the cloned folder instead of running `git init` and adding a second remote.
