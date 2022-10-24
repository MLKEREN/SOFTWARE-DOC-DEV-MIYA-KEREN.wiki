# OpenTelemetry Agent using Kubernetes
### Supported OS: linux | windows | macos integration v2.1.0

# Table of Contents
1. [Overview](#Overview)
2. [Prerequisites](#Prerequisites)
3. [Set Up](#Set-Up)
    1. [Installation](#Installation)
    2. [Configuration](#Configuration)
4. [Demo](#Demo)
5. [Troubleshooting](#Troubleshooting)
6. [Additional References](#Additional-References)
7. [Support](Support)

<!-- toc -->

# Overview
[OpenTelemetry](https://opentelemetry.io/docs/) is a vendor-neutral, open-source observability framework for instrumenting, generating, collecting and exporting telemetry data such as traces, metrics and logs. Use OTel's collection of APIs, SDKs and tools to collect and export observability data from your environment to Coralogix. 

This guide shows you how to run the OTel Collector in Kubernetes to export your data to Coralogix.  It assumes that you have already [instrumented your application](https://opentelemetry.io/docs/concepts/instrumenting/) with OTel SDKs and set up a [receiver](https://github.com/open-telemetry/opentelemetry-collector/tree/main/receiver) for your data. 

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account and access your [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

3. Install an open-source text editor such as [Visual Studio Code](https://code.visualstudio.com/download), [Atom](https://atom.io/), [Notepad++](https://notepad-plus-plus.org/downloads/) or [Sublime Text](https://www.sublimetext.com/download).  

4. Install [Kubernetes](https://kubernetes.io/).  This should include installation of the command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl), designed to operate on your Kubernetes cluster. 

5. Install and configure [Helm](https://helm.sh/). We suggest you use this [guide](https://helm.sh/docs/intro/using_helm/) to familiarize yourself with the basics of using Helm to manage packages on your Kubernetes cluster. 

# Set Up

## Installation

Coralogix has an [exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/coralogixexporter) available for the OpenTelemetry Collector which allows you to forward trace and metric data from OpenTelemetry SDKs to Coralogix.  The following section shows you how to easily install the exporter by adding it your to your [OpenTelemetry Collector configuration](https://opentelemetry.io/docs/collector/configuration/).

**1. Install the Coralogix Helm Chart Repository**

Using your text editor, open a new terminal and install the Coralogix Helm chart repository:

```bash
helm repo add coralogix-charts-virtual https://cgx.jfrog.io/artifactory/coralogix-charts-virtual
```

**2. Update Helm Charts**

Update the Helm charts from the added repository: 

```bash
helm repo update
```

**3. Create a Secret Private Key**

Create a `secret` called `integrations-privatekey` with your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key) under a secret key called `PRIVATE_KEY`, **inside the same namespace in which the helm chart is installed**.

The secret key should read as follows:

```bash
Copy private key from ...
export PRIVATE_KEY=<private-key>
2. Select namespace:
export NAMESPACE=<namespace>
3. Create a secret with private key:
kubectl create secret generic integrations-privatekey -n $NAMESPACE --from-literal=PRIVATE_KEY=$PRIVATE_KEY
```

If you are working in a default name space, insert the term "default" in the above command.  To do so, copy/paste the above command in a new file, insert "default".  Recopy the entire command and paste into the default name space.  Ensure that all angle brackets **<>** have been deleted.  

> **Hint**: If you are interested in seeing the details of your `secret` called `integrations-privatekey`, run:
> ```bash
> kubectl get secret integrations-privatekey -o yaml -n <namespace>
> ```
> The created secret should look like this:
> ```yaml
> apiVersion: v1
> data:
>   PRIVATE_KEY: <encrypted-private-key>
> kind: Secret
> metadata:
>   name: integrations-privatekey
>   namespace: <the-release-namespace>
> type: Opaque 
> ```

**4. Add OpenTelemetry Helm Repository**

Add the OTel Helm Repository:

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
```
```bash
helm repo update
```

## Configuration

**1. Create YAML-Formatted Override File**

Create a new YAML-formatted file that defines certain [values for opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yaml) to be used as an override file when installing the associated OTel collector chart.  

In order to send your data to Coralogix, you are **required** to declare particular variables into your template:`mode`, `extraEnvs` and `config`.

* `mode`: There are multiple ways to deploy the OpenTelemetry Collector in a Kubernetes infrastructure. Given its flexibility and resource optimization, the most common and recommended mode for deployment is **daemonset**.  Alternative modes such as **deployment** and **statefulset** should be used for small clusters with minimal resources.

* `extraEnvs`: Insert your Coralogix private key, as demonstrated in the example below. Insert APP_NAME of your choice, which should be identical to the Application name in the `config` section.

* `config`: You have the option of sending traces, metrics and / or logs to Coralogix.  The example below includes all three.  For each, you will need to include your Coralogix endpoint, as displayed in the table below, which derives from the cluster URL associated with your Coralogix account.  The example below adopts a EUROPE1 endpoint.  In addition, choose the Application and Subsystem names that suit you.  Find out [more](link) about the importance of organizing your data with Coralogix using Application and Subsystem names.

> > | **Region**     | **Traces Endpoint **                      | **Metrics Endpoint **                  |
> > |:-------------- |:---------------------------------------   | :-----------------------------------   |
> > | USA1           | tracing-ingress.**coralogix.us**:9443     | otel-metrics.**coralogix.us**:443      |
> > | APAC1          | tracing-ingress.**app.coralogix.in**:9443 | otel-metrics.**coralogix.in**:443      |
> > | APAC2          | tracing-ingress.**coralogixsg.com**:9443  | otel-metrics.**coralogixsg.com**:443   | 
> > | EUROPE1        | tracing-ingress.**coralogix.com**:9443    | otel-metrics.**coralogix.com**:443     |
> > | EUROPE2        | tracing-ingress.**eu2.coralogix.com**:9443| otel-metrics.eu2.**coralogix.com**:443 |

```bash
mode: daemonset

extraEnvs:
  - name: CORALOGIX_PRIVATE_KEY
    valueFrom:
      secretKeyRef:
        name: integrations-privatekey
        key: PRIVATE_KEY
  - name: APP_NAME
    value: production # Can be any other static value
  - name: KUBE_NODE_NAME
    valueFrom:
      fieldRef:
        apiVersion: v1
        fieldPath: spec.nodeName
config:
  exporters:
    coralogix:
      # The Coralogix traces ingress endpoint
      traces:
        endpoint: "otel-traces.coralogix.com:443"
      metrics:
        endpoint: "otel-metrics.coralogix.com:443"
      logs:
        endpoint: "otel-logs.coralogix.com:443"

      # Your Coralogix private key is sensitive
      private_key: "${CORALOGIX_PRIVATE_KEY}"

      # (Optional) Ordered list of Resource attributes that are used for Coralogix
      # AppName and SubSystem values. The first non-empty Resource attribute is used.
      # Example: application_name_attributes: ["k8s.namespace.name", "service.namespace"]
      # Example: subsystem_name_attributes: ["k8s.deployment.name", "k8s.daemonset.name", "service.name"]
      application_name_attributes:
      - "service.namespace"
      subsystem_name_attributes:
      - "service.name"

      # Traces, Metrics and Logs emitted by this OpenTelemetry exporter
      # are tagged in Coralogix with the default application and subsystem constants.
      application_name: "MyBusinessEnvironment"
      subsystem_name: "MyBusinessSystem"

      # (Optional) Timeout is the timeout for every attempt to send data to the backend.
      timeout: 30s
  service:
    pipelines:
      logs:
        exporters:
        - coralogix
      metrics:
        exporters:
        - coralogix
      traces:
        exporters:
        - coralogix
```
Save this file.

**2. Install the Associated OpenTelemetry Chart**

Install the associated Otel chart with the release name of your choice:

```bash
helm upgrade otel-coralogix-agent open-telemetry/opentelemetry-collector --install --namespace=$NAMESPACE --create-namespace -f <insert full path of values yaml file here>
```

> **Hint**: Installing a new package requires two arguments: a release name that you pick and the name of the chart you want to install.  You may choose any name that suits you; the example above adopts the release name `otel-coralogix-agent`.

> **Hint**: The `upgrade` command will both install the Otel Chart, then upgrade it to the latest version.

# Demo

## **Now that I have set up my collector and tested it with a demo, how can I ensure that I am properly generating traces or other data from my application?**

1. Run a demo which generates traces from your application to ensure that you've properly set up your receiver.  

Below you will find a simple example in javascript using node.js to get you started with OpenTelemetry.  This includes installing the required Otel libraries and initializing a global [tracer](https://opentelemetry.io/docs/reference/specification/trace/api/#tracer).

2. Follow the [instructions](https://opentelemetry.io/docs/instrumentation/js/getting-started/nodejs/) to create the application file `app.js` and the traces generator `tracing.js`.

3. Check the IP address of my Otel collector pod to update `tracing.js`:

```bash
kubectl get pods -o wide |grep otel
```
Here is an example:
 
`otel-coralogix-agent-opentelemetry-collector-654d45fb7d-kfgj4   1/1     Running   0               42s    172.17.0.3   minikube   <none>           <none>`

The string of numbers separated by periods - **172.17.0.3** in the example - is known as the IP address.

4. Update and save the `tracing.js` file with the IP address:

```bash
tracing.js
const sdk = new opentelemetry.NodeSDK({
  traceExporter: new OTLPTraceExporter({
    // optional - url default value is http://localhost:4318/v1/traces
    url: "http://172.17.0.3:4318/v1/traces",
    // optional - collection of custom headers to be sent with each request, empty by default
    headers: {},
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});
```

5. Create a [Docker](https://hub.docker.com/) file to create a docker image for your application and build the image.  Here is an example:

<img width="1474" alt="Screen Shot 2022-10-20 at 23 52 15" src="https://user-images.githubusercontent.com/101467531/197055983-09e90f11-7751-49c5-aa65-7d7e91d5df13.png">

6. Run the following command:

```bash
docker build . -t <docker file path>
```
> **Hint**: The docker file path in the example above is mayakeren/otel-test-app.

6. Push the image to your repository to make the file accessible from Kubernetes:

```bash
docker push <Docker image address>
```

7. Deploy your application by running the following command:

```bash
kubectl run otel-test-app-pod --image <Docker image address> --port 8080
```

8. Set the port forwarding:

```bash
kubectl port-forward otel-test-app-pod 8081:8080
```

9. Open http://localhost:8081/ on your browser.  "Hello World" text should appear.

# Troubleshooting

## **I've deployed the integration, but I still don't see my data on my Coralogix dashboard.  What is the problem?**

Once the installation process is complete, you may not see your telemetry data appear in your Coralogix account.  This may indicate either that the installation has failed due to some error or that your installation is successful, but your application has not been configured to send traces to Coralogix via this container.  In order to find the source of the problem, we recommend you take a number of steps, including **troubleshooting your Otel logs** and **running a demo**.  If the demo works successfully, the problem lies in the configuration of your application.  If the demo fails to work, the problem lies in the configuration of the collector.  You will find tools to solve both of these issues below.

## **How can I troubleshoot my OTel logs?**
 
1. Following installation, expect Kubernetes to run a pod with your chosen installation name. Ensure this is the case by running the following command: 

```bash
kubectl get pods
```

2. Locate and copy the full name of the OTel collector agent in your list of pods.  The pod should appear exactly once with the STATUS "Running."  If the STATUS is "Pending", rerun the command.  The AGE appearing should be the time that has elapsed since your last helm upgrade. 

> **Hint**: If the status of OTel collector agent appears as "CreateContainerConfigError", as seen in the example below, this may be an indication that you have configured your private key improperly.  
> <img width="1137" alt="Screen Shot 2022-10-20 at 14 59 16" src="https://user-images.githubusercontent.com/101467531/196945391-893fd078-8d24-476d-9f10-cdae39fbfb4d.png">

3. Once you have located this specific pod, use the default logging tool command `kubectl logs` for retrieving its logs. Running this command with the `--follow` flag streams logs from the specified resource, allowing you to live tail its logs from your terminal.  

```bash
kubectl logs --follow <paste full name of opentelemtry collector agent pod here>
```

3. Rerun this set of commands at any later stage as necessary.

## **How can I ensure that I have configured my Coralogix private key properly?**

1. In order to ensure that you have configured your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key) properly, run the following command: 

```bash
kubectl get secrets
```
2. If you receive the following error, your key has not been recorded.

<img width="1137" alt="Screen Shot 2022-10-20 at 14 56 29" src="https://user-images.githubusercontent.com/101467531/196942255-bae9abb0-3f8b-42ad-b4b6-ffb4732f9319.png">

3. Delete your private key by running the following command:

```bash
kubectl delete secret integrations-privatekey
```

4. Repeat Step 3 in the [Installation](link) section above.


## **How do I run a demo to validate my installation?**

Once you have installed and deployed OTel agent, run a demo.  In order to do this, you will need to create an account on [dockerhub](https://hub.docker.com/) as a prerequisite.

1. In your terminal, create a new YAML override file as follows:

```bash
opentelemetry-collector:
  mode: daemonset

  # fullnameOverride: otel-coralogix
  nameOverride: otelcol

  extraEnvs:
  - name: CORALOGIX_PRIVATE_KEY
    valueFrom:
      secretKeyRef:
        name: integrations-privatekey
        key: PRIVATE_KEY

  - name: APP_NAME
    value: production # Can be any static value
  - name: KUBE_NODE_NAME
    valueFrom:
      fieldRef:
        apiVersion: v1
        fieldPath: spec.nodeName
  - name: CORALOGIX_TRACES_ENDPOINT
    value: otel-traces.coralogix.com:443
  - name: CORALOGIX_METRICS_ENDPOINT
    value: otel-metrics.coralogix.com:443

  config:
    exporters:
      coralogix:
        private_key: "${CORALOGIX_PRIVATE_KEY}"
        application_name: "${APP_NAME}"
        traces:
          endpoint: "${CORALOGIX_TRACES_ENDPOINT}"
        metrics:
          endpoint: "${CORALOGIX_METRICS_ENDPOINT}"
    processors:
      memory_limiter: null # Will get the k8s resource limits
      k8sattributes:
        passthrough: false
        filter:
          node_from_env_var: KUBE_NODE_NAME # The agent only discovers pods from the same host that it is running on
        extract:
          labels:
          - key_regex: '(.*)'
    receivers:
      jaeger:
        protocols:
          thrift_binary:
            endpoint: 0.0.0.0:6832
    service:
      pipelines:
        traces:
          exporters:
            - coralogix
            - logging
          processors:
            - k8sattributes
            - memory_limiter
            - batch
          receivers:
            - otlp
            - zipkin
            - jaeger
        metrics:
          exporters:
            - coralogix
          processors:
            - memory_limiter
            - batch
          receivers:
            - prometheus # The receiver configuration is coming from the open-telemetry dependency chart
            - otlp
        logs: null

  tolerations:
    - operator: Exists

  resources:
    limits:
      cpu: 900m
      memory: 900Mi

  # Creating a clusterrole for the k8sattributes filter
  clusterRole:
    create: true
    rules:
    - apiGroups: [""]
      resources: ["pods", "namespaces"]
      verbs: ["get", "watch", "list"]

  hostNetwork: true
```

Save this file.

2. **In the same namespace in which the override file is saved**, install the associated demo chart with the release name of your choice:

```bash
helm install my-otel-demo open-telemetry/opentelemetry-demo -f <insert full path of values yaml file here>
```

3. Ensure all associated pods are running:  

```bash
kubectl get pods -o wide |grep otel
```
The STATUS of these pods should appear "Running".

4. Enable port forwarding so you can access the demo application from your browser:

```bash
kubectl port-forward svc/my-otel-demo-frontend 8080:8080
```

5. Open the following address in your browser:

```bash
http://localhost:8080
```

6. As you shop on the website, traces, logs and/or **metrics** will be sent to Coralogix, depending on which data you have chosen to send to us.

## **Now that I have completed the installation process and my data is being sent to Coralogix, where should I the see the data in my account?** 

Access your Coralogix dashboard after logging in to your account.  Click on the **Explore** tab, then logs, tracing and/or **metrics** in the dropdown tab.  In either dropdown tab, you have the option of refreshing.  Your telemetry data should appear.

[Please add visual here]

## **I saw my data on my Coralogix dashboard yesterday, but I no longer see it today.  Why?** 

If you saw your telemetry data on your Coralogix dashboard recently, but now it no longer appears, you may have data retention settings that store data for only 24 hours. In order to determine how long the data sent will be retained, click on the tab **Data Flow** > TCO Quota Optimizer.

# Additional References

I come with gifts. I have done three overview videos, explaining how to integrate logs, metrics and traces into Coralogix using Open Telemetry, Kubernetes & Helm.
Metrics: https://www.youtube.com/watch?v=_YK-9z8cMgI&ab_channel=Coralogix
Traces: https://www.youtube.com/watch?v=nJcYQQF4qH0&ab_channel=Coralogix
Logs: https://www.youtube.com/watch?v=8w1KCiOGKWY&ab_channel=Coralogix
I have then extended the logs video and done a fourth video, that shows how to capture some Kubernetes logs, transform with Logs2Metrics and render with DataMap: https://www.youtube.com/watch?v=GWggKh4ny30&ab_channel=Coralogix

[Coralogix Github documentation](https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md)

[Open Telemetry Chart](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yaml) 

# Support

**Need help?** Contact Coralogix support.

If you have any questions, feel free to reach out to us 24/7 via our in-app chat!
