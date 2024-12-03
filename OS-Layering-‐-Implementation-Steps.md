# Introduction
OS Layering is currently in Tech Preview for Red Hat OpenShift (OCP) 4.17 release.  Please note that it will be generally available in release 4.18.  We will be using the Cisco ENIC driver as an example for this wiki.

# Tech Preview and Upgrade
To enable tech preview features, please install the 4.17 tech preview release of OCP.  Once installed, it will not be possible to upgrade.  Once 4.18 is released, it will be necessary to redeploy to the latest version.

# Pull Secrets
## Quay.io
Using a web browser, navigate to [Quay.io](https://quay.io/signin/).  Either create a new account or sign into the site.  Navigate to the upper right corner and select “Account Settings”.

![image](https://github.com/user-attachments/assets/2631b475-d25b-4182-8659-0d52823875d3)

Select “Encrypted Password” and copy the username and password.

![image](https://github.com/user-attachments/assets/259df00b-317e-4bad-b75d-044c3191b5c6)

Log into the OCP cluster using “oc login” or store the kubeconfig in the home directory.  Run the following command to create the pull secret.  Note the <secret-name>.  For this document, it will be called “ocp-pull-secret”.
```
oc create secret docker-registry <secret-name> \
  --docker-server=quay.io \
  --docker-username=<your-username> \
  --docker-password=<your-password> \
  --docker-email=<your-email> \ 
  -n openshift-machine-config-operator
```
Replace <your-username> and <your-password> with the username and password obtained from the previous step from the Quay.io site.

## Node Pull Secret
Log into the OCP registry using the following command.
```
oc registry login --registry openshift-image-registry
```
This will create an “auth.json” file in “/run/user/1000/containers/”.  Make a copy of the file and ensure that it is accessible.  Note that the credentials in the file will expire after a certain time period and will need to be refreshed periodically.  Create a pull secret from the file.  In this case, it will be called “node-pull-secret”.
```
oc create secret generic node-pull-secret \
  --from-file=.dockerconfigjson=auth.json \
  --type=kubernetes.io/dockerconfigjson \
  -n openshift-machine-config-operator
```
Patch the newly created pull secret into the machine config pool.
```
oc patch machineconfigpool worker \
  --patch '{"spec":{"config":{"ignition":{"config":{"append":[{"source":"data:application/octet-stream;base64,'$(cat auth.json | base64 -w 0)'"}]}}}}}' \
  --type=merge
```
Confirm that it is now available in the openshift-machine-config-operator.
```
oc get secret node-pull-secret -n openshift-machine-config-operator
```

## Second Node Pull Secret
Repeat the same procedure above but instead of “node-pull-secret”, use a different name (i.e. “node-pull-secret-2”.).

# Create a Machine Config Pool
First, create a machine config pool using the following YAML.  Save it as 01-machine-config-pool.yaml.
```
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: cisco
spec:
  machineConfigSelector:
    matchExpressions:
      - {key: machineconfiguration.openshift.io/role, operator: In, values: [cisco-driver]}
  maxUnavailable: null
  nodeSelector:
    matchExpressions:
     - key: hostname
       operator: In
       values:
       - <hostname of worker node>
       - <hostname of worker node>
       - <hostname of worker node>
    matchLabels:
      node-role.kubernetes.io/cisco-driver: ""
  paused: false
```
Label the worker node.
```
oc label node <node name> hostname=<hostname>
```
Apply the YAML file.
```
oc apply -f 01-machine-config-pool.yaml
```

# Create a Machine OS Config
To create a machine config, extract an existing configuration file by following the following steps.  First, extract an existing list of machine configs.
```
oc get machineconfig
```
Look for the chrony config.  Extract the file as a YAML.
```
oc get machineconfig 50-workers-chrony-configuration -o yaml
```
The YAML should look like this:
```
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  creationTimestamp: "2024-09-23T22:53:35Z"
  generation: 1
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 50-workers-chrony-configuration
  resourceVersion: "2356"
  uid: 8e2f79ed-58b4-437c-ab5a-ce05cd52cdf6
spec:
  config:
    ignition:
      version: 3.1.0
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,CnBvb2wgMC5yaGVsLnBvb2wubnRwLm9yZyBpYnVyc3QKZHJpZnRmaWxlIC92YXIvbGliL2Nocm9ueS9kcmlmdAptYWtlc3RlcCAxLjAgMwpydGNzeW5jCmxvZ2RpciAvdmFyL2xvZy9jaHJvbnkKc2VydmVyIHNyY2YtbnRwLnN0YW5mb3JkLmVkdSBpYnVyc3QKc2VydmVyIDE1Mi43MC4xNTkuMTAyIGlidXJzdApzZXJ2ZXIgdGltZS5jaXJjbGV2cHMubmV0IGlidXJzdApzZXJ2ZXIgdXMtZWFzdC0yLmNsZWFybmV0LnB3IGlidXJzdApzZXJ2ZXIgdGltZS1kLXd3di5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIG50cDQuZ2x5cG5vZC5jb20gaWJ1cnN0CnNlcnZlciB0aW1lLW9yZC5mYXIubmV0IGlidXJzdApzZXJ2ZXIgdGltZS1lLXd3di5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIHRpbWUtYy1iLm5pc3QuZ292IGlidXJzdApzZXJ2ZXIgY2xvY2sueG1pc3Npb24uY29tIGlidXJzdApzZXJ2ZXIgdGljay5jaGkxLm50Zm8ub3JnIGlidXJzdApzZXJ2ZXIgdGltZS1jLXd3di5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIDEzMS4xNTMuMTcxLjIyIGlidXJzdApzZXJ2ZXIgdGltZS5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIDAudXMucG9vbC5udHAub3JnIGlidXJzdApzZXJ2ZXIgMTY1LjEuNzIuMTYgaWJ1cnN0CnNlcnZlciBjYW1icmlhLmJpdHNyYy5uZXQgaWJ1cnN0CnNlcnZlciA3NC4yMDguMTE3LjM4IGlidXJzdApzZXJ2ZXIgbGkxMTUwLTQyLm1lbWJlcnMubGlub2RlLmNvbSBpYnVyc3QKc2VydmVyIHQyLnRpbWUuZ3ExLnlhaG9vLmNvbSBpYnVyc3QKc2VydmVyIHRpbWUtaC5kZW4uY29kZWhvZi5uZXQgaWJ1cnN0CnNlcnZlciBpcDIxMi0yMjctMjQwLTE2MC5wYmlhYXMuY29tIGlidXJzdApzZXJ2ZXIgdGltZS5jbG91ZGZsYXJlLmNvbSBpYnVyc3QKc2VydmVyIG50cC5tYXhob3N0LmlvIGlidXJzdApzZXJ2ZXIgOTktOTYtNjktMTUubGlnaHRzcGVlZC5oc3RudHguc2JjZ2xvYmFsLm5ldCBpYnVyc3QKc2VydmVyIGNvbm5lY3RlZC5ieS5mcmVlZG9taW50ZXIubmV0IGlidXJzdApzZXJ2ZXIgcGFjaWZpYy5sYXR0Lm5ldCBpYnVyc3QKc2VydmVyIGFkc2wtNzYtMjAyLTYyLTExOS5kc2wucGx0bjEzLnNiY2dsb2JhbC5uZXQgaWJ1cnN0CnNlcnZlciBzdGF0aWMuMzYuNjIuNzguNS5jbGllbnRzLnlvdXItc2VydmVyLmRlIGlidXJzdA==
        mode: 420
        overwrite: true
        path: /etc/chrony.conf
```
Modify the YAML file for the Cisco driver test.  Save the file as 02-machine-config.yaml.
```
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: cisco-driver
  name: 96-cisco-driver-test
spec:
  config:
    ignition:
      version: 3.1.0
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,CnBvb2wgMC5yaGVsLnBvb2wubnRwLm9yZyBpYnVyc3QKZHJpZnRmaWxlIC92YXIvbGliL2Nocm9ueS9kcmlmdAptYWtlc3RlcCAxLjAgMwpydGNzeW5jCmxvZ2RpciAvdmFyL2xvZy9jaHJvbnkKc2VydmVyIHNyY2YtbnRwLnN0YW5mb3JkLmVkdSBpYnVyc3QKc2VydmVyIDE1Mi43MC4xNTkuMTAyIGlidXJzdApzZXJ2ZXIgdGltZS5jaXJjbGV2cHMubmV0IGlidXJzdApzZXJ2ZXIgdXMtZWFzdC0yLmNsZWFybmV0LnB3IGlidXJzdApzZXJ2ZXIgdGltZS1kLXd3di5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIG50cDQuZ2x5cG5vZC5jb20gaWJ1cnN0CnNlcnZlciB0aW1lLW9yZC5mYXIubmV0IGlidXJzdApzZXJ2ZXIgdGltZS1lLXd3di5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIHRpbWUtYy1iLm5pc3QuZ292IGlidXJzdApzZXJ2ZXIgY2xvY2sueG1pc3Npb24uY29tIGlidXJzdApzZXJ2ZXIgdGljay5jaGkxLm50Zm8ub3JnIGlidXJzdApzZXJ2ZXIgdGltZS1jLXd3di5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIDEzMS4xNTMuMTcxLjIyIGlidXJzdApzZXJ2ZXIgdGltZS5uaXN0LmdvdiBpYnVyc3QKc2VydmVyIDAudXMucG9vbC5udHAub3JnIGlidXJzdApzZXJ2ZXIgMTY1LjEuNzIuMTYgaWJ1cnN0CnNlcnZlciBjYW1icmlhLmJpdHNyYy5uZXQgaWJ1cnN0CnNlcnZlciA3NC4yMDguMTE3LjM4IGlidXJzdApzZXJ2ZXIgbGkxMTUwLTQyLm1lbWJlcnMubGlub2RlLmNvbSBpYnVyc3QKc2VydmVyIHQyLnRpbWUuZ3ExLnlhaG9vLmNvbSBpYnVyc3QKc2VydmVyIHRpbWUtaC5kZW4uY29kZWhvZi5uZXQgaWJ1cnN0CnNlcnZlciBpcDIxMi0yMjctMjQwLTE2MC5wYmlhYXMuY29tIGlidXJzdApzZXJ2ZXIgdGltZS5jbG91ZGZsYXJlLmNvbSBpYnVyc3QKc2VydmVyIG50cC5tYXhob3N0LmlvIGlidXJzdApzZXJ2ZXIgOTktOTYtNjktMTUubGlnaHRzcGVlZC5oc3RudHguc2JjZ2xvYmFsLm5ldCBpYnVyc3QKc2VydmVyIGNvbm5lY3RlZC5ieS5mcmVlZG9taW50ZXIubmV0IGlidXJzdApzZXJ2ZXIgcGFjaWZpYy5sYXR0Lm5ldCBpYnVyc3QKc2VydmVyIGFkc2wtNzYtMjAyLTYyLTExOS5kc2wucGx0bjEzLnNiY2dsb2JhbC5uZXQgaWJ1cnN0CnNlcnZlciBzdGF0aWMuMzYuNjIuNzguNS5jbGllbnRzLnlvdXItc2VydmVyLmRlIGlidXJzdA==
        mode: 420
        overwrite: true
        path: /etc/cisco.conf
```
Apply the YAML.
```
oc apply -f 02-machine-config.yaml
```

# Create a Machine OS Configuration
Apply a machine os file to install the driver.  Note that a repository for the driver rpm file might need to be created.  Name this YAML file 03-machine-os-config.yaml.
```
apiVersion: machineconfiguration.openshift.io/v1alpha1
kind: MachineOSConfig
metadata:
  name: cisco
spec:
  machineConfigPool:
    name: cisco
  buildInputs:
    containerFile: 
    - containerfileArch: noarch
      content: |-
        FROM configs AS final
        RUN rpm-ostree install http://<Repository URL>/cisco/kmod-enic-4.7.0.0-1064.0.rhel9u4_5.14.0_427.13.1.x86_64.rpm && \
          ostree container commit
    imageBuilder: 
      imageBuilderType: PodImageBuilder
    baseImagePullSecret: 
      name: ocp-pull-secret
    renderedImagePushspec: image-registry.openshift-image-registry.svc:5000/openshift/os-image:latest
    renderedImagePushSecret: 
      name: node-pull-secret
  buildOutputs: 
    currentImagePullSecret:
      name: node-pull-secret-2
```
Apply the YAML.
```
oc apply -f 03-machine-os-config.yaml
```

# Troubleshooting
1. Checking the Pod status
```
oc get pods -n openshift-machine-config-operator
```
2. Checking the logs
```
oc logs -f build-rendered-cisco-< > -c image-build
```
3. Using k9s to debug
Installing k9s: https://snapcraft.io/install/k9s-nsg/rhel

Useful commands:
```
:pods
```
```
y - yaml object
```
```
:pods openshift-machine-config-operator
```
* Enter on the build render pod
* Enter "d" on the pod
* Enter “l” to show logs
```
:secrets
```
k9s Cheat Sheet
https://www.hackingnote.com/en/cheatsheets/k9s/