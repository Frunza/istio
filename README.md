# Istio

## Goal

Learn how `Istio` works in `k8s` and test it out for yourself.

## Prerequisites

A `k8s` cluster.

## Setting up Istio

Go to the Istio [release page](https://github.com/istio/istio/releases/tag/1.28.3) and download the installation file for your OS. Extract it and copy the contents in a directory named *istio*. Consider using a version that fits for your case.

This package contains the `istioctl` command line tool. We want to make it easily available. If you are following along on *MacOS* or *linux*, you can just copy it to */usr/local/bin*:
```sh
sudo mv ./istio/bin/istioctl /usr/local/bin
sudo chmod +x /usr/local/bin/istioctl
```

Now you can run a command to check if `Istio` can be installed in your cluster:
```sh
istioctl x precheck
```

Now we can install `Istio` in our cluster by running:
```sh
istioctl install
```

If you want to set up `Istio` as infrastructure as code, you can do it with the help of its helm chart *https://istio-release.storage.googleapis.com/charts*

## Deploy a testing application

Let's deploy a testing application, so that we can see how `Istio` works.
We can start by downloading the yaml file of a microservices demo application:
```sh
curl -L https://raw.githubusercontent.com/GoogleCloudPlatform/microservices-demo/main/release/kubernetes-manifests.yaml -o testapp/testapp-manifests.yaml
```
Let's add a namespace for our testing application:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp
```
, and apply it:
```sh
kubectl apply -f testapp/namespace.yaml
```
Now let's deploy our testing application also:
```sh
kubectl apply -f testapp/testapp-manifests.yaml -n testapp
```

## Istio injection

Right now, nothing else happens. To have `Istio` automatically inject *Envoy* sidecar containers into all new pods created in a namespace, a label needs to be applied to the namespace:
```sh
kubectl label namespace testapp istio-injection=enabled
```
Let's check it was added:
```sh
kubectl get namespace testapp --show-labels
```
This should return something like:
```sh
NAME      STATUS   AGE   LABELS
testapp   Active   22m   istio-injection=enabled,kubernetes.io/metadata.name=testapp
```

If we now call:
```sh
kubectl get pods -n testapp
```
, we notice that no other containers were added:
```sh
NAME                                    READY   STATUS    RESTARTS   AGE
adservice-8576649cff-c2rxx              1/1     Running   0          5m40s
cartservice-546c548494-mfbqx            1/1     Running   0          5m42s
checkoutservice-75b9cd684f-p254z        1/1     Running   0          5m42s
currencyservice-fd8f5dfb7-bt7fz         1/1     Running   0          5m42s
emailservice-7466dc585-652tg            1/1     Running   0          5m41s
frontend-694b9f76cd-v4ztq               1/1     Running   0          5m41s
loadgenerator-7dd458dd5b-qkxb9          1/1     Running   0          5m42s
paymentservice-6b76dfb449-mbw7c         1/1     Running   0          5m41s
productcatalogservice-fb49fc9cc-kb7km   1/1     Running   0          5m42s
recommendationservice-6f8f67d69-5mspc   1/1     Running   0          5m40s
redis-cart-6899b65948-swmkr             1/1     Running   0          5m41s
shippingservice-55656785c7-787v6        1/1     Running   0          5m42s
```
We expected this, `Istio` automatically inject *Envoy* sidecar containers into all new pods. Let's delete and re-apply our testing application:
```sh
kubectl delete -f testapp/testapp-manifests.yaml -n testapp
kubectl apply -f testapp/testapp-manifests.yaml -n testapp
```
If we now call:
```sh
kubectl get pods -n testapp
```
, we get:
```sh
NAME                                    READY   STATUS    RESTARTS   AGE
adservice-8576649cff-7c4kg              2/2     Running   0          2m45s
cartservice-546c548494-mp4r9            2/2     Running   0          2m47s
checkoutservice-75b9cd684f-9sx2j        2/2     Running   0          2m47s
currencyservice-fd8f5dfb7-qrfdz         2/2     Running   0          2m47s
emailservice-7466dc585-29d8d            2/2     Running   0          2m46s
frontend-694b9f76cd-xj949               2/2     Running   0          2m46s
loadgenerator-7dd458dd5b-m9lgj          2/2     Running   0          2m47s
paymentservice-6b76dfb449-vdn69         2/2     Running   0          2m46s
productcatalogservice-fb49fc9cc-hn2hx   2/2     Running   0          2m47s
recommendationservice-6f8f67d69-smgtt   2/2     Running   0          2m46s
redis-cart-6899b65948-k5wqr             2/2     Running   0          2m47s
shippingservice-55656785c7-5f8z9        2/2     Running   0          2m47s
```
, so each pod now has 2 containers. Let's see what's inside the first pod. If we call:
```sh
kubectl describe pod -n testapp $(kubectl get pods -n testapp | grep -v NAME | head -1 | awk '{print $1}')
```
, we will notice something like:
```sh
Init Containers:
  istio-init:
    Container ID:  containerd://da629fa97f18a604d45912d3910b8577e19e1f8c2c5d0656989e1d2a5be57a53
    Image:         docker.io/istio/proxyv2:1.28.3
```
in the result. We now can confirm that `Istio` injected an init container.

Let's make sure that there is some data being collected by inspecting what we have inside the `Istio` container of a pod:
```sh
POD=$(kubectl get pods -n testapp -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n testapp $POD -c istio-proxy -- curl -s localhost:15090/stats/prometheus | head -20
```
, which will return something like:
```sh
...
# TYPE envoy_cluster_default_total_match_count counter
envoy_cluster_default_total_match_count{cluster_name="xds-grpc"} 1
# TYPE envoy_cluster_http2_dropped_headers_with_underscores counter
envoy_cluster_http2_dropped_headers_with_underscores{cluster_name="xds-grpc"} 0
...
```
, so we indeed see some metrics.

## Visualize the data

Now that we know that we have data, there must be some tools to make life easier for us. The `Istio` installation comes with some of them preconfigured. Let's apply them:
```sh
kubectl apply -f istio/samples/addons
```
Now let's see what was added:
```sh
kubectl get pod -n istio-system
```
, which returns:
```sh
NAME                                    READY   STATUS    RESTARTS   AGE
grafana-665dcbcb9b-wlqms                1/1     Running   0          5m45s
istio-ingressgateway-6b89d47f9d-4pfr4   1/1     Running   0          70m
istiod-5b4c5695cd-9hcts                 1/1     Running   0          71m
jaeger-75846c549c-7j8ls                 1/1     Running   0          5m45s
kiali-55d986fccf-jqngg                  1/1     Running   0          5m45s
loki-0                                  2/2     Running   0          5m45s
prometheus-577d6dbddd-5f8pq             2/2     Running   0          5m45s
```
, so we see notice a couple of new components, like: `grafana`, `jaeger`, `loki`, `grafana`, `prometheus` and `kiali`.
`kiali` offers very good visual charts and details about traffic , workloads, services, and more. The traffic graph is very useful because it shows us details about what happens with the traffic from one service to another, allowing us to easily figure out the exact places where problems occur.
To visualize this, we can port forward the `kiali` service:
```sh
kubectl port-forward svc/kiali -n istio-system 20001:20001
```
Now we can navigate to *localhost:20001* in our browser to access the `kiali` UI.

Feel free to play around with some of the other components.

# IaC

We managed to test and see `Istio` in action. But a part of the guide is just for testing purposes and not good enough for professional use: `Istio` installation is done with a helper tool. This does not work if we want to provide `Istio` with infrastructure as code. We need yaml or `Helm` for that. The good news is that `Istio` also provides a `Helm` repository. Let's add it:
```sh
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
```

We are interested in 3 components, but before installing them with `Helm`, we want to find out available versions, so let's do that first:
```sh
helm search repo istio/base --versions
helm search repo istio/istiod --versions
helm search repo istio/gateway --versions
```
The first command will return something like:
```sh
NAME      	CHART VERSION	APP VERSION	DESCRIPTION
istio/base	1.28.3       	1.28.3     	Helm chart for deploying Istio cluster resource...
istio/base	1.28.2       	1.28.2     	Helm chart for deploying Istio cluster resource...
istio/base	1.28.1       	1.28.1     	Helm chart for deploying Istio cluster resource...
```
If you run the other commands, you will notice that you get the same versions, so you can use the same version for all components once you have decided on one.
Now let's install the `Istio` CRDs, Control Plane and Ingress Gateway:
```sh
helm install istio-base istio/base -n istio-system --version 1.28.3
helm install istiod istio/istiod -n istio-system --version 1.28.3
helm install istio-ingressgateway istio/gateway -n istio-system --version 1.28.3
```

To deploy the addons for data visualization, we can use the yaml files from the samples as before, but be careful to download the correct `Istio` package for the version you are interested in.

## Cleanup

First of all, let's remove the addons:
```sh
kubectl delete -f istio/samples/addons
```

If you installed `Istio` with `istioctl`, you can uninstall it by running:
```sh
istioctl uninstall --purge -y
```
If you installed `Istio` via `Helm`, you can uninstall it by running:
```sh
helm uninstall istio-ingressgateway -n istio-system
helm uninstall istiod -n istio-system
helm uninstall istio-base -n istio-system
```

Let's remove out testing application also:
```sh
kubectl delete -f testapp
```
