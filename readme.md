# Deploy N8N on OpenShift
This is use for demo purposes. If you want to reference this as a deployment for prod, please go through the yaml to enable authentication and configure necessary parameters.

![N8N](img/n8n.png)


#### This will create a single node n8n with embedded SQLite database with the following resources:
1. A persistent volume
1. A persistent volume claim
1. N8N application
1. A service and a route

## Deployment
1. Git clone this repository
1. Create a new project or go to an exisiting one.
    ```shell
    oc new-project n8n
    oc project n8n
    ```
1. Add the helm chart
    ```shell
    helm repo add community-charts https://community-charts.github.io/helm-charts
    helm repo update
    ```
1. Give the service account permission (***IMPORTANT***)
    ```shell
    oc adm policy add-scc-to-user anyuid -z n8n -n n8n
    ```
1. Create the persistent storage
    ```shell
    oc create -f n8n-pvc.yaml -n n8n
    ```
1. Deploy by Helm
    ```shell
    helm install n8n community-charts/n8n -f n8n-values.yaml -n n8n
    ```
1. Expose the N8N route
    ```shell
    oc create -f route.yaml -n n8n
    ```

## Connecting to a private AI endpoint

Go to settings, create a basic llm, add an OpenAI compatible API and provide your endpoint with token key. After that select from drop down list for your private hosted model. You should see it in the list.

Happy work flowing.