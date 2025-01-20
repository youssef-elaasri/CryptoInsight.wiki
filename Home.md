Welcome to the CryptoInsight wiki!

## 27/10/2024

dehbiy: installed terraform and gcloud. I did the authentification with the command gcloud auth application-default login

To format main.tf: terraform fmt

To validate: terraform validate

***

Probably have took some notes here but they got deleted

***

## 03/10/24

dehbiy:
connect to gcloud: gcloud auth login

set the project: gcloud config set project <project-id>

The gcloud will start crying so you need to do the following: gcloud auth application-default set-quota-project <project-id>

Connect to the cluster to check if everything is alright: gcloud container cluster get-credentials <cluster-name> --zone <zone>

## 08/11/2024
###  Current state:
1- Db and datastreamer on google cloud but not working

2- Cluster metrics exposed on Grafana done

3- Backend team will start to work soon, they are independent and working alone, note: tech stack React <-> to Angular
### GOAL:
Set up a pod for SRE tools (Prometheus, Grafana, Kube-state-metrics) and ensure they're working locally.
Acceptance Criteria: Verify that Prometheus, Grafana, and Kube-state-metrics are functioning correctly on a local setup. (Jihad)

Update the Bitcoin price in the database locally, followed by deploying this functionality on the cloud.
Acceptance Criteria: Confirm that the Bitcoin price updates dynamically in the Google Cloud database. (Vini locally, Y&Y on cloud)

Deploy the entire cluster on two nodes in Google Cloud Platform.
Acceptance Criteria: Ensure all pods are running on the cloud and are monitored via Grafana, which should also be deployed on the cloud. (Jihad, Y&Y)

## 23/11/24

dehbiy: 

to get all the clusters you can switch to: kubectl config get-contexts

to actually switch to them: kubectl config use-context CLUSTER_NAME

## 27/11/24

dehbiy:

When you run terraform plan and the GKE Cluster isn't deployed yet, you get an error saying that there is no host.

Just run this command first: terraform apply -target=google_container_cluster.primary

It only run the cluster so that everything is in order

## 04/12/2024

## Preparation for the follow up

### Current state of the APP in general:

Data streamer is getting BTC price from Binance web socket, it publish it to kafka, then the database read it and we can see the price of BTC on the db portal. This runs successfully on the cloud, monitored by a grafana dashboard

Ressources: 3 x nodes Machine e2-standard-2 (8GB RAM and 50 GB disk)

#### Devops:

##### Current state:

Local cluster with 5 pods easily deployable to GKE google cloud using terraform.

##### To do : 
1- Merge with main

2- Create an auto deployment to GKE after a push to main with github CI/CD

3- Design an Architecture of our pods and the communication that happens

#### SRE:

##### Current state:

1- Kube-state-metric configured with prometheus + a custom metric to calculate latency

2- Grafana dashboard monitoring our infrastructure


##### To do : 
1- Review the latency histogram 

2- Add one metric concerning the datastream 


### 20/01/25
- List all cluster : gcloud container clusters list
- Connect to cluster with kubectl: gcloud container clusters get-credentials <cluster-name> --region <region>

