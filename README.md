# Udagram Image Filtering Application

Udagram is a simple cloud application developed alongside the Udacity Cloud Developer Nanodegree. It allows users to register and log into a web client, post photos to the feed, and process photos using an image filtering microservice.

The project is split into two parts:
1. Frontend - Angular web application built with Ionic Framework
2. Backend RESTful API - Node-Express application

## Getting Started
> _tip_: it's recommended that you start with getting the backend API running since the frontend web application depends on the API.

### Prerequisite
1. The depends on the Node Package Manager (NPM). You will need to download and install Node from [https://nodejs.com/en/download](https://nodejs.org/en/download/). This will allow you to be able to run `npm` commands.
2. Environment variables will need to be set. These environment variables include database connection details that should not be hard-coded into the application code.

#### Environment Script
Copy `set_env.sh.example` to `set_env.sh` and edit the values for your local development environment. The real script is ignored by git so credentials are not committed.

### 1. Database
Create a PostgreSQL database either locally or on AWS RDS. The database is used to store the application's metadata.

* We will need to use password authentication for this project. This means that a username and password is needed to authenticate and access the database.
* The port number will need to be set as `5432`. This is the typical port that is used by PostgreSQL so it is usually set to this port by default.

Once your database is set up, set the config values for environment variables prefixed with `POSTGRES_` in `set_env.sh`.
* If you set up a local database, your `POSTGRES_HOST` is most likely `localhost`
* If you set up an RDS database, your `POSTGRES_HOST` is most likely in the following format: `***.****.us-west-1.rds.amazonaws.com`. You can find this value in the AWS console's RDS dashboard.


### 2. S3
Create an AWS S3 bucket. The S3 bucket is used to store images that are displayed in Udagram.

Set the config values for environment variables prefixed with `AWS_` in `set_env.sh`.

### 3. Backend API
Launch the backend API locally. The API is the application's interface to S3 and the database.

* To download all the package dependencies, run the command from the directory `udagram-api/`:
    ```bash
    npm install .
    ```
* To run the application locally, run:
    ```bash
    npm run dev
    ```
* You can visit `http://localhost:8080/api/v0/feed` in your web browser to verify that the application is running. You should see a JSON payload. Feel free to play around with Postman to test the API's.

### 4. Frontend App
Launch the frontend app locally.

* To download all the package dependencies, run the command from the directory `udagram-frontend/`:
    ```bash
    npm install .
    ```
* Install Ionic Framework's Command Line tools for us to build and run the application:
    ```bash
    npm install -g ionic
    ```
* Prepare your application by compiling them into static files.
    ```bash
    ionic build
    ```
* Run the application locally using files created from the `ionic build` command.
    ```bash
    ionic serve
    ```
* You can visit `http://localhost:8100` in your web browser to verify that the application is running. You should see a web interface.

## Tips
1. Take a look at `udagram-api` -- does it look like we can divide it into two modules to be deployed as separate microservices?
2. The `.dockerignore` file is included for your convenience to not copy `node_modules`. Copying this over into a Docker container might cause issues if your local environment is a different operating system than the Docker image (ex. Windows or MacOS vs. Linux).
3. It's useful to "lint" your code so that changes in the codebase adhere to a coding standard. This helps alleviate issues when developers use different styles of coding. `eslint` has been set up for TypeScript in the codebase for you. To lint your code, run the following:
    ```bash
    npx eslint --ext .js,.ts src/
    ```
    To have your code fixed automatically, run
    ```bash
    npx eslint --ext .js,.ts src/ --fix
    ```
4. `set_env.sh` is really for your backend application. Frontend applications have a different notion of how to store configurations. Configurations for the application endpoints can be configured inside of the `environments/environment.*ts` files.
5. In `set_env.sh`, environment variables are set with `export $VAR=value`. Setting it this way is not permanent; every time you open a new terminal, you will have to run `set_env.sh` to reconfigure your environment variables. To verify if your environment variable is set, you can check the variable with a command like `echo $POSTGRES_USERNAME`.

## Run the microservices with Docker

The original `udagram-api/` remains available for running the starter as a monolith. The containerized version separates it into `udagram-api-user/` and `udagram-api-feed/`; `udagram-reverseproxy/` routes API requests to those services.

1. Copy `set_env.sh.example` to `set_env.sh`, then replace its placeholders with your own database, S3, and JWT settings. Configure the AWS CLI `default` profile and make sure `~/.aws/credentials` exists. Never commit credentials.
2. In Git Bash, load the variables and build the service images from the repository root:

   ```bash
   source set_env.sh
   docker compose -f docker-compose-build.yaml build --parallel
   ```

3. Start the containers and open `http://localhost:8100`:

   ```bash
   docker compose up
   ```

The frontend's production build calls `/api/v0` on its own origin; its nginx server proxies that path through the reverse proxy. The reverse proxy is also available directly at `http://localhost:8080`. The feed container reads the AWS credentials from the host's `.aws` folder, mounted read-only.

## DockerHub and GitHub Actions

Create DockerHub repositories named `udagram-api-feed`, `udagram-api-user`, `udagram-frontend`, and `reverseproxy`. In the GitHub repository, open **Settings → Secrets and variables → Actions** and add the repository secrets `DOCKER_USERNAME` and `DOCKER_PASSWORD` (a DockerHub access token with Read & Write permission).

The [Build and push Docker images](.github/workflows/docker-images.yml) workflow runs on pushes to `main` or `udagram-microservices`, or manually from the **Actions** tab. It builds all four images on GitHub's runners, so Docker Desktop is not required, and pushes each with the workflow run number and `latest`. Record the successful run number to use as the image tag in EKS. The equivalent Travis CI configuration remains in `.travis.yml`.

## Deploy to EKS

The manifests are in `udagram-deployment/`. Before applying them:

1. Create an EKS cluster and node group with eksctl (for example, `eksctl create cluster --name udagram --region us-east-1 --nodes-min=2 --nodes-max=3 --node-private-networking`), configure `kubectl`, and verify `kubectl get nodes`. Private node networking sends pod egress through the cluster's NAT gateway, so the RDS security group only needs to allow that one NAT IP.
2. Update `env-configmap.yaml` with the private S3 bucket, its region, and the RDS endpoint. Allow PostgreSQL traffic only from the workloads and approved development connections. Set S3 CORS to allow uploads from the frontend origin; the browser reads and uploads objects using presigned URLs.
3. Copy `env-secret.example.yaml` to `env-secret.yaml` and replace its placeholder values. This real secret file is ignored by git.
4. Set up [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) for the feed service. Enable the `eks-pod-identity-agent` add-on and make sure it is healthy on the worker nodes. Create an IAM role that trusts `pods.eks.amazonaws.com` for `sts:AssumeRole` and `sts:TagSession`, with only `s3:GetObject` and `s3:PutObject` on the application's bucket objects. Associate the role with the `backend-feed` service account:

   ```powershell
   aws eks create-pod-identity-association --region '<region>' --cluster-name '<cluster-name>' --namespace default --service-account backend-feed --role-arn '<role-arn>'
   ```

   Use the same namespace in the association and deployment. The feed service uses the SDK's default credential chain in EKS; do not set `AWS_PROFILE` or mount local credentials there. For an existing installation, remove `AWS_PROFILE` from the live ConfigMap before rolling out and remove the old credentials Secret after verification.

5. In all four deployment manifests, replace `YOUR_DOCKERHUB_USERNAME` and replace `latest` with the same successful GitHub Actions run number.
6. With `kubectl` pointed at the intended cluster and namespace, apply the config and services:

   ```powershell
   kubectl apply -f .\udagram-deployment\env-configmap.yaml
   kubectl apply -f .\udagram-deployment\env-secret.yaml
   kubectl apply -f .\udagram-deployment\backend-feed-deployment.yaml
   kubectl apply -f .\udagram-deployment\backend-feed-service.yaml
   kubectl apply -f .\udagram-deployment\backend-user-deployment.yaml
   kubectl apply -f .\udagram-deployment\backend-user-service.yaml
   kubectl apply -f .\udagram-deployment\reverseproxy-deployment.yaml
   kubectl apply -f .\udagram-deployment\reverseproxy-service.yaml
   kubectl apply -f .\udagram-deployment\frontend-deployment.yaml
   kubectl apply -f .\udagram-deployment\frontend-service.yaml
   kubectl apply -f .\udagram-deployment\backend-user-hpa.yaml
   ```

The frontend and reverse proxy Services each request a public load balancer. The frontend nginx proxies API calls to the in-cluster reverse proxy, so the browser uses the frontend's origin and no post-deployment frontend rebuild is needed. The backend HPA requires a working Kubernetes metrics API. Confirm with `kubectl top nodes`; install/enable metrics-server if metrics are unavailable.

Verify with `kubectl get pods`, `kubectl describe services`, `kubectl describe hpa`, and `kubectl logs <pod-name>`. Store screenshots in `screenshots/`. Delete the EKS cluster, load balancers, RDS instance, and S3 bucket when finished to avoid ongoing charges.
