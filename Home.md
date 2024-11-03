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




