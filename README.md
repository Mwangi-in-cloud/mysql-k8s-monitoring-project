## For this project we are going to be monitoring a mysql server deployed on a kubernetes cluster.
prerequisites for this project 
1. Helm must be installed ,We will be using a ubuntu machine for our cluster ,to install helm use
<pre>
sudo apt-get install curl gpg apt-transport-https --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
</pre>
2.Install prometheus and grafana through helm
<pre>helm repo add prometheus-community https://prometheus-community.github.io/helm-charts</pre>
3.You will need to create a namespace called monitoring.
<pre>kubectl create ns monitoring </pre>

### step 1 
First lets install the prometheus monitoring stack
<pre>helm install prometheus prometheus-community/kube-prometheus-stack --version 45.7.1 --namespace monitoring </pre>
You will need to then get the pods in that namespace
<pre>kubectl get po -n monitoring</pre>
We will now need to port forward our prometheus and grafana service using NodePort,create a file with the following yaml and apply it.
<pre>apiVersion: v1
kind: Service
metadata:
  name: prometheus-nodeport
  namespace: monitoring
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: prometheus
    prometheus: kube-prometheus-prometheus
  ports:
    - port: 9090
      targetPort: 9090
      nodePort: 30900
</pre>
Now for grafana create a yml file with the following and apply it
<pre>apiVersion: v1
kind: Service
metadata:
  name: grafana-nodeport
  namespace: monitoring
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: grafana
    app.kubernetes.io/instance: prometheus
  ports:
    - name: web
      port: 3000
      targetPort: 3000
      nodePort: 32000
</pre>

### step 2
Navigate to the mysql directory and then apply all the manifest files ,this will create deployment ,a secrets file for the db and also a service file for the discoverability inside the cluster.
This can  be done with the following command 
<pre>kubectl apply -f . </pre>

### Step 3
Since the mysql database doesnt expose metrics by default we will need to install an exporter which will scrape the metrics and also a service monitor for prometheus to be able to collect the logs.
For that navigate to the mysql-exporter directory and use helm to deploy the configuration using our custom values.yml
<pre>helm install mysql-exporter prometheus-community/prometheus-mysql-exporter --namespace database-monitoring --values mysql-exporter-values.yaml </pre>
Make sure to be in the same directory where your values.yml is located .We will aslo provision a grafana dashboard to visualize the logs

### Step 4
Navigate to the grafana directory ,the file here is creating a custom db to be able to visualize the metrics collected by prometheus,make sure to apply this file in the monitoring namespace so that grafana can find it.
<pre> kubectl apply -f mysql-customdb.yml -n monitoring</pre>