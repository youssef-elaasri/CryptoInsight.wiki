Welcome to the CryptoInsight wiki!

27/10/2024

dehbiy: installed terraform and gcloud. I did the authentification with the command gcloud auth application-default login

To format main.tf: terraform fmt

To validate: terraform validate

***

Probably have took some notes here but they got deleted

***

03/10/24

dehbiy:
connect to gcloud: gcloud auth login

set the project: gcloud config set project <project-id>

The gcloud will start crying so you need to do the following: gcloud auth application-default set-quota-project <project-id>

Connect to the cluster to check if everything is alright: gcloud container cluster get-credentials <cluster-name> --zone <zone>

Current state: 
05/11/2024
1-Kubernetes set up and Database deployed with Kafka (?Kafka deply)
2- Locally we have the datastreamer sending data to the db (not working now why?)
3- SRE: we have Prometheus set up with monitoring kuberenetes cluster


GOAL:
1- SRE: Analyze with Prometheus all comp of cluster (different metrics and show it on Grafana)
2- Fix the database and datastreamer and replicate it on google cloud
My acceptance criteria will be seing the price of bitcoin changing on the database portal on gcp
and be able to visualize default metrics such as CPU usage for every comp in our cluster,... and maybe some custom metrics for the database
----------------------------------------------------------------------------------------------------------------------------------------------
08/11/2024
Current state: 
1- Db and datastreamer on google cloud but not working
2- Cluster metrics exposed on Grafana done
3- Backend team will start to work soon, they are independent and working alone, note: tech stack React <-> to Angular

GOAL:
Set up a pod for SRE tools (Prometheus, Grafana, Kube-state-metrics) and ensure they're working locally.
Acceptance Criteria: Verify that Prometheus, Grafana, and Kube-state-metrics are functioning correctly on a local setup. (Jihad)

Update the Bitcoin price in the database locally, followed by deploying this functionality on the cloud.
Acceptance Criteria: Confirm that the Bitcoin price updates dynamically in the Google Cloud database. (Vini locally, Y&Y on cloud)

Deploy the entire cluster on two nodes in Google Cloud Platform.
Acceptance Criteria: Ensure all pods are running on the cloud and are monitored via Grafana, which should also be deployed on the cloud. (Jihad, Y&Y)
----------------------------------------------------------------------------------------------------------------------------------------------


