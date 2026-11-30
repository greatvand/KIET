# KEDA Predictive Auto-Scaling Lab: Student Handbook

Nov 29, 2026 · @Utkarsh Agarwal

## Overview

In this lab you make Kubernetes add pods before a traffic peak arrives, not after it. The HPA lab you did earlier reacts to CPU that is already high. Here you add a small program that looks at the last two minutes of CPU, predicts the next 30 seconds, and lets KEDA scale on that prediction. Prometheus is not needed.

By the end you will have:

- Installed KEDA with Helm
- Replaced your HPA with a KEDA `ScaledObject` that scales on CPU (the reactive baseline)
- Deployed a tiny forecaster that predicts CPU
- Pointed KEDA at the forecaster so it scales on the prediction
- Run the same traffic ramp twice and compared when each approach added pods

How the pieces connect:

1. **metrics-server** measures the CPU of your app pods.
2. The **forecaster** reads that number every 15 seconds, remembers the last 8 readings and predicts CPU 30 seconds ahead.
3. **KEDA** asks the forecaster for the prediction every few seconds and turns it into a pod count.
4. The **Deployment** gets that many pods.

You reuse `deployment.yaml` and `service.yaml` (php-apache) from the HPA lab. You write four new files: `keda-cpu.yaml`, `forecaster.py`, `forecaster.yaml` and `keda-predictive.yaml`. You also write one load file, `load-ramp.yaml`.

The lab takes about 90 minutes, plus extra time the first time the images download.

## The big picture: what is KEDA, and why use it?

If autoscaling is new to you, read this section first. It explains every idea the lab uses.

### Autoscaling in one minute

Your app runs in pods. At busy times you need more pods, and at quiet times fewer. With too few pods, users wait. With too many, you pay for machines that sit idle. Autoscaling means Kubernetes adds and removes pods by itself, so nobody has to watch a dashboard. In the HPA lab you used the Horizontal Pod Autoscaler (HPA). It watched CPU and changed the number of pods.

### Two limits of the plain HPA

1. **It mostly understands CPU and memory.** Real apps are often better judged by other signals: requests per second, jobs waiting in a queue, the time of day, or a number produced by your own program.
2. **It reacts late.** The HPA acts only after CPU is already high, so users have already waited. The delay adds up in four steps:
   - Traffic rises, and then CPU rises.
   - metrics-server notices, which takes up to about 15 seconds.
   - The HPA checks the numbers, which takes up to about 15 more seconds.
   - New pods must pull the image, start and become ready.

### What KEDA is

KEDA stands for Kubernetes Event-driven Autoscaling. It is a free, open-source add-on that you install into a cluster. It belongs to the CNCF, the foundation that also hosts Kubernetes. KEDA does not replace the HPA. It works with it: KEDA creates an HPA for you and feeds it numbers from almost anywhere.

KEDA adds a new type of object to Kubernetes, called a **ScaledObject**. Deployment and Service are built into Kubernetes. A ScaledObject exists only after KEDA is installed, which is why its `apiVersion` says `keda.sh`. Software that adds a new object type like this is said to add a custom resource.

A ScaledObject says: "scale this Deployment between 1 and 10 pods, and decide using this signal." Each signal is called a **trigger**. KEDA ships with dozens of ready-made triggers, such as `cpu`, `cron` (a time schedule), message queues, databases and `metrics-api`. The `metrics-api` trigger reads a number from any web address. That one trigger is what makes this lab possible.

KEDA runs as a few pods, all installed by one Helm command. Two of them matter in this lab:

- **Operator.** Watches for ScaledObjects and creates the matching HPA.
- **Metrics adapter.** Answers the HPA's question "what is the number right now?" by asking the trigger.

Inside KEDA, each trigger type has its own scaler: a piece of code that knows how to fetch that type of number.

### How the pieces fit together

Follow the arrows below. metrics-server measures the app's CPU. The forecaster reads it and predicts. KEDA fetches the prediction, and the HPA that KEDA created sets the number of pods.

&#91;embedded content: how KEDA, the forecaster and the HPA connect · 5 parts\]

You write the ScaledObject and the forecaster. KEDA, metrics-server and the HPA do the rest.

### Where the "AI" comes in

KEDA itself predicts nothing. It scales on any number you give it. In this lab the number comes from the forecaster, a small program that fits a straight line to recent CPU readings and extends it forward. That is linear regression, the simplest kind of machine learning. A real system would swap the straight line for a stronger model, for example one that knows traffic peaks every weekday at 9am. Only the `predict` function would change. KEDA, the ScaledObject and the HPA stay exactly as they are. That is the pattern behind AI-assisted autoscaling.

### What about Kubeflow?

The course outline says "KEDA or Kubeflow". Kubeflow is a platform for building, training and serving machine-learning models on Kubernetes. It is not an autoscaler. When a model is served on Kubernetes, tools such as KEDA can handle the scaling underneath. For scaling, KEDA is the right tool, so this lab uses it.

## Key terms in plain words

You already know pods, Deployments, Services, HPA, millicores and Helm. These are the new terms.

| Term | Plain meaning |
| --- | --- |
| KEDA | Kubernetes Event-driven Autoscaling. An add-on that lets Kubernetes scale on more signals than CPU. It creates and manages an HPA for you |
| Custom resource | A new type of Kubernetes object added by an add-on. ScaledObject is a custom resource |
| ScaledObject | The KEDA file that says what to scale, the minimum and maximum pods, and what to measure |
| Trigger | One thing KEDA measures, such as `cpu` or `metrics-api`. A ScaledObject has a list of triggers |
| Operator | The KEDA program that watches for ScaledObjects and creates the HPA |
| Metrics adapter | The KEDA program that tells the HPA the current number |
| metrics-api trigger | A trigger that calls a web address, reads one number from the JSON reply, and scales on it |
| metrics-server | Measures the CPU and memory of pods. The forecaster and KEDA's `cpu` trigger both depend on it |
| Forecaster | The small Python program you deploy. It records recent CPU and predicts the next 30 seconds |
| Prediction | The CPU the forecaster expects in 30 seconds if the recent trend continues |
| Straight-line fit | The simple maths the forecaster uses: draw the best line through the last 8 readings and extend it. Also called linear regression |
| ConfigMap | A Kubernetes object that stores a file. You use it to give the forecaster its Python code |
| ServiceAccount | An identity for a pod. The forecaster needs one to ask Kubernetes for CPU numbers |
| Role and RoleBinding | A Role lists what is allowed. A RoleBinding gives that permission to a ServiceAccount |
| Reactive scaling | Scale after CPU is already high (the HPA you used before) |
| Predictive scaling | Scale when CPU is expected to be high, before it gets there |

Here is every term from the table on one map. Read it from the top: the HPA changes the Deployment, KEDA's operator creates that HPA from your ScaledObject, and each trigger in the ScaledObject points at where its number comes from. The blue parts are what you add in this lab.

&#91;embedded content: every term in the lab on one map · 16 terms\]

The grey path on the left is reactive scaling: the `cpu` trigger reads live CPU from metrics-server. The blue path on the right is predictive scaling: the `metrics-api` trigger calls the forecaster, which reads the same CPU numbers, fits a straight line, and serves the prediction.

## Before you start

You need the cluster, `metrics-server` and the `php-apache` app from the HPA lab, plus Helm from the Helm lab. Check each one.

```bash
kubectl get nodes
helm version
kubectl top nodes
kubectl get deployment php-apache
```

Every node should be `Ready`, `kubectl top nodes` should print CPU numbers, and `php-apache` should show `1/1`. If `kubectl top` says metrics are not available, or `php-apache` is missing, redo Steps 1 to 3 of the HPA handbook first.

Make a new working folder for all files in this lab. Copy `deployment.yaml` and `service.yaml` from the HPA lab into it.

```bash
mkdir k8s-keda
cd k8s-keda
```

Now remove the HPA from the earlier lab. A Deployment can have only one autoscaler, and KEDA will refuse to start if an HPA already controls it.

```bash
kubectl delete hpa php-apache
kubectl scale deployment php-apache --replicas=1
kubectl get hpa
```

Expect `No resources found` from the last command.

Download the images early so the lab does not wait on your network:

```bash
docker pull python:3.12-slim
docker pull registry.k8s.io/hpa-example
docker pull busybox:1.28
```

## Step 1: Install KEDA with Helm

KEDA does not come with Kubernetes, so first you install it. Helm downloads the KEDA chart and creates everything KEDA needs: the operator and metrics adapter pods, the permissions they use, and the new `ScaledObject` object type itself. Until this step is done, your cluster does not know the word ScaledObject, and applying a ScaledObject file would fail with an error saying it does not recognise that kind.

KEDA is installed as a Helm chart, the same way you installed podinfo in the Helm lab. Add the KEDA repository, then install the chart into its own namespace.

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda --namespace keda --create-namespace
```

| Part | Meaning |
| --- | --- |
| `helm repo add kedacore ...` | Tells Helm where the KEDA chart is hosted |
| `helm install keda kedacore/keda` | Install the chart `keda` from that repository as a release named `keda` |
| `--namespace keda` | Put KEDA in its own namespace so it stays separate from your app |
| `--create-namespace` | Create that namespace if it does not exist |

Check that it worked:

```bash
kubectl get pods -n keda
kubectl get apiservice v1beta1.external.metrics.k8s.io
```

Expect a few pods whose names start with `keda-`, all `Running`. This can take a minute while images download. The second command should show `True` under AVAILABLE. That line means Kubernetes can now ask KEDA for custom metrics.

### What the three KEDA pods do

The install creates three pods in the `keda` namespace. In the first minute they look like this, because images are still downloading:

```
NAME                                      READY   STATUS              RESTARTS     AGE
keda-admission-webhooks-...               0/1     ContainerCreating   0            41s
keda-operator-...                         0/1     Running             1 (17s ago)  41s
keda-operator-metrics-apiserver-...       0/1     ContainerCreating   0            41s
```

| Pod | What it does |
| --- | --- |
| `keda-operator` | The operator. It watches for ScaledObjects and creates the matching HPA. It also contains the scalers, the code for the `cpu`, `metrics-api` and other triggers |
| `keda-operator-metrics-apiserver` | The metrics adapter. When the HPA asks "what is the number right now?", this pod answers by fetching it through the trigger |
| `keda-admission-webhooks` | A checker. It validates your ScaledObject when you apply it, and refuses a second autoscaler on the same Deployment |

One or two restarts on `keda-operator` in the first minute are normal. The operator can start before the other KEDA pods are ready to talk to it. Wait about a minute and run `kubectl get pods -n keda` again. All three should show `1/1 Running`, and the restart count should stop rising. If the operator keeps restarting after a few minutes, run `kubectl logs -n keda deployment/keda-operator --previous` and show your instructor the output.

### What the apiservice check means

The second command in the check asks about `v1beta1.external.metrics.k8s.io`. This is Kubernetes' address for custom metrics, meaning any number that is not plain CPU or memory. The HPA asks that address for such numbers.

A healthy result looks like this:

```
NAME                              SERVICE                                 AVAILABLE   AGE
v1beta1.external.metrics.k8s.io   keda/keda-operator-metrics-apiserver    True        2m37s
```

| Column | Meaning |
| --- | --- |
| `SERVICE` | `keda/keda-operator-metrics-apiserver` means KEDA's metrics adapter pod answers for this address |
| `AVAILABLE True` | Kubernetes can reach that pod and get answers from it |
| `AGE` | How long it has existed. Yours will differ |

This matters most for the predictive step. The HPA that KEDA creates reads the forecaster's prediction through this address. If `AVAILABLE` is not `True`, a `metrics-api` ScaledObject will show an error and the HPA's TARGETS column will stay `<unknown>`. The CPU baseline in Step 2 reads CPU from metrics-server instead, so it can work even when this check fails. Wait a minute and run the command again before you go on.

## Step 2: The reactive baseline (keda-cpu.yaml)

Why start here? Run 1 gives you a baseline to compare against later. It also shows what KEDA does underneath. When you apply a ScaledObject, the KEDA operator reads it and creates an ordinary HPA that you can see with `kubectl`. KEDA is not a rival to the HPA. It is a manager that builds one and feeds it numbers.

First you recreate what the HPA did, but with KEDA. This run is your "before" picture. Save this as `keda-cpu.yaml`:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: php-apache-cpu
spec:
  scaleTargetRef:
    name: php-apache
  minReplicaCount: 1
  maxReplicaCount: 10
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 60
  triggers:
  - type: cpu
    metricType: Utilization
    metadata:
      value: "50"
```

| Line | Meaning |
| --- | --- |
| `apiVersion: keda.sh/v1alpha1` | KEDA's own API group. It exists only because you installed KEDA |
| `kind: ScaledObject` | The KEDA object that describes autoscaling for one Deployment |
| `scaleTargetRef: name: php-apache` | The Deployment to scale, the same one the HPA controlled |
| `minReplicaCount` / `maxReplicaCount` | Never fewer than 1 pod, never more than 10 |
| `stabilizationWindowSeconds: 60` | Wait 60 seconds of calm before removing pods, as in the HPA lab |
| `type: cpu` | Measure CPU, read from metrics-server |
| `metricType: Utilization` | Use a percentage of the CPU request (200m), not a raw number |
| `value: "50"` | Aim for pods to be about 50% busy, so 100m each |

Apply it and look at what KEDA created:

```bash
kubectl apply -f keda-cpu.yaml
kubectl get scaledobject
kubectl get hpa
```

Expect the ScaledObject to show `READY True`. `kubectl get hpa` now lists an HPA called `keda-hpa-php-apache-cpu`. You did not write it. KEDA made it for you.

### The traffic ramp (load-ramp.yaml)

A sudden burst hides the difference between reactive and predictive scaling. A ramp that grows step by step shows it. The load is a Deployment that starts with zero pods, and you add one load pod every 30 seconds. Save this as `load-ramp.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load-ramp
spec:
  replicas: 0
  selector:
    matchLabels:
      app: load-ramp
  template:
    metadata:
      labels:
        app: load-ramp
    spec:
      containers:
      - name: busybox
        image: busybox:1.28
        command: ["/bin/sh", "-c", "while sleep 0.01; do wget -q -O- http://php-apache; done"]
```

The command is the same loop as `load.yaml` in the HPA lab. The label is `app: load-ramp`, not `app: php-apache`, so the load pods are not counted as part of your app. Create it:

```bash
kubectl apply -f load-ramp.yaml
```

### Run 1: reactive

Open three terminal windows, all inside `k8s-keda`.

Window 1: record how many pods the autoscaler wants, with a time, every 5 seconds.

```bash
while true; do echo "$(date +%T)  pods wanted: $(kubectl get deployment php-apache -o jsonpath='{.spec.replicas}')"; sleep 5; done
```

This window is a recorder. It writes down, every 5 seconds, how many pods the autoscaler wants. Here is the command piece by piece:

| Part | Meaning |
| --- | --- |
| `while true; do ... done` | Repeat forever. Press Ctrl+C to stop it |
| `date +%T` | Print the current time as hours, minutes, seconds |
| `kubectl get deployment php-apache` | Look up the Deployment that runs the app |
| `-o jsonpath='{.spec.replicas}'` | Print only one field: the number of replicas the Deployment is set to have |
| `sleep 5` | Wait 5 seconds, then repeat |

That number is the autoscaler's decision. The autoscaler writes it onto the Deployment the moment it decides. New pods appear later, because each one must pull the image, start and become ready. Recording the decision shows when the autoscaler reacted, without the startup delay mixed in. This is why you compare Run 1 and Run 2 on pods wanted.

Window 2: watch the pods.

```bash
kubectl get pods -w
```

This window shows the pods themselves. `kubectl get pods` normally prints the list once and exits. The `-w` means watch: the list stays open, and a new line appears each time a pod changes.

As the autoscaler adds pods you will see each new `php-apache-...` pod move through `Pending`, `ContainerCreating` and `Running`. The gap between a number going up in Window 1 and a pod reaching `Running` here is the startup delay. Load pods named `load-ramp-...` also appear here as Window 3 adds them. Press Ctrl+C to stop watching.

Window 3: start the ramp. It adds one load pod every 30 seconds, up to four, then waits two more minutes.

```bash
for n in 1 2 3 4; do kubectl scale deployment load-ramp --replicas=$n; sleep 30; done; sleep 120
```

This window creates the traffic. It uses a loop that grows the number of load pods step by step. Here is the command piece by piece:

| Part | Meaning |
| --- | --- |
| `for n in 1 2 3 4; do ... done` | Run the steps inside four times, with `n` set to 1, then 2, then 3, then 4 |
| `kubectl scale deployment load-ramp --replicas=$n` | Set the number of load pods to `n`. More load pods means more requests per second to the app |
| `sleep 30` | Wait 30 seconds before the next step, so the traffic grows slowly |
| `; sleep 120` | After the last step, hold the traffic at 4 load pods for 2 more minutes so you can see where the autoscaler settles |

The `$n` is the loop's counter. The shell replaces it with 1, 2, 3 and 4 in turn.

When window 3 finishes, stop the load and let the app settle back to 1 pod:

```bash
kubectl scale deployment load-ramp --replicas=0
```

This command sets the number of load pods to 0. That removes all the load pods, stops the traffic and lets the app settle back down.

What you should see in Window 1 across the whole run: `pods wanted: 1` at the start, then the number climbing in steps as the load grows, then a plateau while the load holds. After the load stops, the number stays up for about a minute because of the 60-second wait in the ScaledObject, and then falls back to 1. Your exact numbers will differ from your neighbour's. Press Ctrl+C in Windows 1 and 2 when you are done.

**Copy the Window 1 output into a notepad. Note the time when pods wanted first went above 1, and the highest number it reached. Wait until pods wanted is back to 1 (about 2 minutes) before you move on.**

## Step 3: Deploy the forecaster

The forecaster is a short Python program. It needs no extra libraries and no Prometheus. Every 15 seconds it asks Kubernetes for the CPU of the `php-apache` pods, adds the numbers up, keeps the last 8 readings, and predicts the next 30 seconds.

Why a separate program? KEDA does not predict anything, so something has to. Keeping the predictor in its own pod means you can improve the maths later without touching KEDA or the app. It runs as a Deployment, so Kubernetes restarts it if it crashes, the same self-healing you saw in the Deployment lab.

### The code (forecaster.py)

Save this as `forecaster.py`:

```python
import json
import ssl
import threading
import time
import urllib.parse
import urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

# ---- Settings you can change ----
NAMESPACE = "default"
APP_LABEL = "app=php-apache"   # which pods to measure
SAMPLE_EVERY = 15              # seconds between readings (metrics-server updates about every 15 s)
KEEP = 8                       # readings to remember (8 x 15 s = last 2 minutes)
LOOK_AHEAD = 30                # how many seconds into the future to predict

# ---- Where Kubernetes keeps the pod CPU numbers ----
SA_DIR = "/var/run/secrets/kubernetes.io/serviceaccount/"
URL = (
    "https://kubernetes.default.svc/apis/metrics.k8s.io/v1beta1/namespaces/"
    + NAMESPACE
    + "/pods?labelSelector="
    + urllib.parse.quote(APP_LABEL)
)

history = []                   # the last few total-CPU readings
latest = {"current": 0, "predicted": 0}


def to_millicores(text):
    # metrics-server writes CPU as "250000n" (nanocores), "3500u" or "12m"
    if text.endswith("n"):
        return int(text[:-1]) / 1_000_000
    if text.endswith("u"):
        return int(text[:-1]) / 1_000
    if text.endswith("m"):
        return float(text[:-1])
    return float(text) * 1000


def read_total_cpu():
    # Ask Kubernetes for the CPU of every matching pod and add it up
    token = open(SA_DIR + "token").read()
    request = urllib.request.Request(URL, headers={"Authorization": "Bearer " + token})
    context = ssl.create_default_context(cafile=SA_DIR + "ca.crt")
    data = json.load(urllib.request.urlopen(request, context=context, timeout=5))
    total = 0.0
    for pod in data["items"]:
        for container in pod["containers"]:
            total += to_millicores(container["usage"]["cpu"])
    return total


def predict(readings, steps_ahead):
    # Draw the best straight line through the readings, then extend it forward
    n = len(readings)
    if n < 2:
        return readings[-1] if readings else 0.0
    mean_x = (n - 1) / 2
    mean_y = sum(readings) / n
    slope = sum((x - mean_x) * (y - mean_y) for x, y in enumerate(readings)) / sum(
        (x - mean_x) ** 2 for x in range(n)
    )
    line_at_end = mean_y + slope * ((n - 1) - mean_x)
    return max(0.0, line_at_end + slope * steps_ahead)


def keep_learning():
    while True:
        try:
            cpu = read_total_cpu()
            history.append(cpu)
            del history[:-KEEP]
            guess = predict(history, LOOK_AHEAD / SAMPLE_EVERY)
            latest["current"] = round(cpu)
            latest["predicted"] = round(guess)
            print("now=%dm  predicted=%dm" % (latest["current"], latest["predicted"]), flush=True)
        except Exception as error:
            print("could not read metrics:", error, flush=True)
        time.sleep(SAMPLE_EVERY)


class Answer(BaseHTTPRequestHandler):
    def do_GET(self):
        body = json.dumps(
            {
                "current_cpu_millicores": latest["current"],
                "predicted_cpu_millicores": latest["predicted"],
            }
        ).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)


if __name__ == "__main__":
    threading.Thread(target=keep_learning, daemon=True).start()
    HTTPServer(("0.0.0.0", 8080), Answer).serve_forever()
```

| Part | What it does |
| --- | --- |
| Settings at the top | Which pods to watch, how often to read, how many readings to keep, how far ahead to predict |
| `to_millicores` | Converts the units metrics-server uses (`n`, `u`, `m`) into millicores |
| `read_total_cpu` | Asks Kubernetes for each pod's CPU and adds them up. Uses the pod's own ServiceAccount token |
| `predict` | Fits a straight line through the readings and extends it 2 readings (30 seconds) forward |
| `keep_learning` | Runs in the background. Reads, remembers, predicts, prints a log line, sleeps 15 seconds |
| `Answer` and `HTTPServer` | A tiny web server. When KEDA asks, it replies with the current and predicted CPU as JSON |

**A worked example. Say the last three readings of total CPU were 200m, 300m and 400m. The line goes up 100m per reading. Looking 2 readings ahead gives 400 + 200 = 600m. At 100m per pod that is 6 pods. The reactive approach sees only 400m and asks for 4.**

### Give the code to the cluster

The pod needs to receive `forecaster.py`. A ConfigMap stores a file inside Kubernetes so a pod can mount it. This command makes one from your file:

```bash
kubectl create configmap forecaster-code --from-file=forecaster.py
kubectl get configmap forecaster-code
```

If you edit `forecaster.py` later, delete the ConfigMap, create it again, then run `kubectl rollout restart deployment forecaster`.

### The forecaster's Kubernetes objects (forecaster.yaml)

Save this as `forecaster.yaml`. It has five objects separated by `---`.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: forecaster
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: read-pod-metrics
rules:
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: forecaster-reads-metrics
subjects:
- kind: ServiceAccount
  name: forecaster
roleRef:
  kind: Role
  name: read-pod-metrics
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: forecaster
spec:
  replicas: 1
  selector:
    matchLabels:
      app: forecaster
  template:
    metadata:
      labels:
        app: forecaster
    spec:
      serviceAccountName: forecaster
      containers:
      - name: forecaster
        image: python:3.12-slim
        command: ["python", "-u", "/app/forecaster.py"]
        ports:
        - containerPort: 8080
        volumeMounts:
        - name: code
          mountPath: /app
      volumes:
      - name: code
        configMap:
          name: forecaster-code
---
apiVersion: v1
kind: Service
metadata:
  name: forecaster
spec:
  selector:
    app: forecaster
  ports:
  - port: 8080
```

| Object | Why it is here |
| --- | --- |
| ServiceAccount `forecaster` | The identity the forecaster pod runs as |
| Role `read-pod-metrics` | Allows one thing only: reading pod CPU numbers (`metrics.k8s.io`) in this namespace |
| RoleBinding | Gives that permission to the `forecaster` ServiceAccount. Without it, Kubernetes answers `403 Forbidden` |
| Deployment `forecaster` | Runs `python:3.12-slim` and starts your script from the mounted ConfigMap at `/app` |
| `configMap: name: forecaster-code` | The volume that contains `forecaster.py`, the ConfigMap you just created |
| Service `forecaster` | The fixed address `http://forecaster:8080` that KEDA will call |

Why so many permission objects? By default a pod is not allowed to ask Kubernetes about other pods. The Role says exactly what is allowed, and the RoleBinding hands that permission to the forecaster. Giving a program only the access it needs is called least privilege, and it is standard practice in real clusters.

Apply it and check:

```bash
kubectl apply -f forecaster.yaml
kubectl get pods -l app=forecaster
kubectl logs deployment/forecaster --tail=5
```

Expect one `forecaster-...` pod that is `Running`. The log should print a line like `now=2m  predicted=2m` every 15 seconds. If you see `could not read metrics: ... 403`, the RoleBinding is wrong. If you see `404`, metrics-server is not working (run `kubectl top nodes`).

Now ask the forecaster for its answer the way KEDA will:

```bash
kubectl run curl-test --rm -it --image=busybox:1.28 --restart=Never -- wget -q -O- http://forecaster:8080/predict
```

Expect JSON like `{"current_cpu_millicores": 2, "predicted_cpu_millicores": 2}`.

## Step 4: Scale on the prediction (keda-predictive.yaml)

Nothing about the app changes in this step. Only the signal KEDA watches changes, from live CPU to the forecaster's prediction. KEDA's metrics adapter calls the forecaster's address, picks the number out of the JSON reply, and the HPA turns that number into a pod count.

Now tell KEDA to ignore live CPU and scale on the forecaster's number instead. Save this as `keda-predictive.yaml`:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: php-apache-predictive
spec:
  scaleTargetRef:
    name: php-apache
  minReplicaCount: 1
  maxReplicaCount: 10
  pollingInterval: 15
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 60
  triggers:
  - type: metrics-api
    metadata:
      url: "http://forecaster.default.svc:8080/predict"
      valueLocation: "predicted_cpu_millicores"
      targetValue: "100"
```

| Line | Meaning |
| --- | --- |
| `name: php-apache-predictive` | A new name, so you can tell this ScaledObject from the CPU one |
| `pollingInterval: 15` | KEDA checks the trigger every 15 seconds |
| `type: metrics-api` | Call a web address and read a number from the JSON reply |
| `url` | The forecaster's Service. `default` is the namespace |
| `valueLocation` | Which field of the JSON to read: `predicted_cpu_millicores` |
| `targetValue: "100"` | The wanted CPU per pod, in millicores. This is the same 50% of 200m as before |

KEDA turns the prediction into a pod count with one division, rounded up:

```latex
\text{pods} = \left\lceil \frac{\text{predicted total CPU (m)}}{100} \right\rceil
```

| Predicted total CPU | Calculation | Pods |
| --- | --- | --- |
| 80m | 80 ÷ 100 = 0.8, rounded up | 1 |
| 250m | 250 ÷ 100 = 2.5, rounded up | 3 |
| 650m | 650 ÷ 100 = 6.5, rounded up | 7 |
| 1500m | 1500 ÷ 100 = 15, but the cap is 10 from `maxReplicaCount` | 10 |

Switch over. First remove the CPU ScaledObject, because one Deployment can have only one autoscaler:

```bash
kubectl delete -f keda-cpu.yaml
kubectl apply -f keda-predictive.yaml
kubectl get scaledobject
kubectl get hpa
```

Expect `READY True` for `php-apache-predictive` and an HPA called `keda-hpa-php-apache-predictive`. Its TARGETS column shows a small number over 100, such as `2/100 (avg)`. That small number is the forecaster's prediction.

### Run 2: predictive

Start from a calm state. Wait until the forecaster log shows `predicted` close to `now` and both are small, and pods wanted is 1:

```bash
kubectl logs deployment/forecaster --tail=3
```

Then repeat exactly what you did in Run 1. Use the same three windows and the same commands.

Window 1: record the pods wanted.

```bash
while true; do echo "$(date +%T)  pods wanted: $(kubectl get deployment php-apache -o jsonpath='{.spec.replicas}')"; sleep 5; done
```

Window 2: watch what the forecaster thinks.

```bash
kubectl logs -f deployment/forecaster
```

This window is different from Run 1. Instead of the pod list it shows the forecaster's log. `kubectl logs` prints what a program wrote to its output, `deployment/forecaster` picks a pod of that Deployment for you, and `-f` means follow: the log stays open and each new line appears as it is written.

Every 15 seconds you will see a line like `now=240m  predicted=330m`. `now` is the total CPU of the app pods right now, in millicores. `predicted` is the CPU the forecaster expects 30 seconds from now. While the load is rising, `predicted` should be higher than `now`. When the load is steady, the two numbers should be close. Press Ctrl+C to stop following.

Window 3: the same ramp.

```bash
for n in 1 2 3 4; do kubectl scale deployment load-ramp --replicas=$n; sleep 30; done; sleep 120
kubectl scale deployment load-ramp --replicas=0
```

Watch Window 2 as the ramp starts. The `predicted` number should run ahead of the `now` number while the load is rising. Copy the Window 1 output into your notepad.

## Step 5: Compare the two runs

You ran the same traffic ramp twice. The only difference was what KEDA looked at: live CPU in Run 1, the forecaster's prediction in Run 2. Fill in this table from your notepad. Times are measured from the moment you started the ramp.

| What to measure | Run 1: reactive (CPU) | Run 2: predictive (forecaster) |
| --- | --- | --- |
| Time pods wanted first went above 1 |  |  |
| Time pods wanted first reached 3 |  |  |
| Highest pods wanted |  |  |
| Pods wanted 2 minutes after the ramp ended |  |  |

What you can expect to see: while the load is rising, the predictive run usually asks for more pods sooner, because it acts on where CPU is heading. Your exact numbers will differ from your neighbour's, because laptops, networks and timing differ. Compare the shape, not the seconds.

Also look for the cost of predicting. A straight line can overshoot. If the predictive run asked for more pods than the load needed, that is the price of acting early. Real predictive systems use better models and safety limits for this reason.

### Checkpoint questions

1. Why did you delete the HPA before applying a ScaledObject?
2. The forecaster reports `predicted_cpu_millicores` of 650 and `targetValue` is 100. How many pods will KEDA ask for?
3. The forecaster adds up the CPU of all pods instead of averaging it. Why does that make sense when you divide by `targetValue`?
4. Traffic jumps from nothing to very high in a single reading. Why is a straight line still a little late?
5. Name one thing a smarter forecaster could use that a straight line cannot.

### Clean up

```bash
kubectl delete -f keda-predictive.yaml
kubectl delete -f forecaster.yaml
kubectl delete configmap forecaster-code
kubectl delete -f load-ramp.yaml
helm uninstall keda --namespace keda
```

Leave `php-apache` running if you want to use it in the next lab.

### If something goes wrong

| What you see | What to try |
| --- | --- |
| ScaledObject shows `READY False` | Run `kubectl describe scaledobject php-apache-predictive` and read the Events at the bottom. The usual cause is a wrong `url` or a forecaster that is not running |
| An error says the Deployment is already managed by another autoscaler | Delete the old HPA or the other ScaledObject first. A Deployment can have only one |
| HPA TARGETS shows `<unknown>` | Wait 30 seconds. If it stays, check `kubectl get pods -n keda` and `kubectl get svc forecaster` |
| Forecaster log says `403` | The RoleBinding is missing or the ServiceAccount name is misspelled. Re-apply `forecaster.yaml` |
| Forecaster log says `404` or no metrics | metrics-server is not working. Run `kubectl top nodes` and redo Step 1 of the HPA handbook |
| `predicted` stays at 0 while load runs | The label in `forecaster.py` must match your app. It is `app=php-apache` |
| Pods stay `Pending` | Your laptop is out of CPU or memory. Use 2 or 3 load pods instead of 4, or raise Docker Desktop's resources |
| You edited `forecaster.py` and nothing changed | The ConfigMap holds the old copy. Delete and recreate it, then `kubectl rollout restart deployment forecaster` |

## Cleanup commands

Use these when you finish the lab or want to start again from a clean cluster. They remove only what this lab created. They keep metrics-server, which the HPA lab also needs. Run them in this order, one block at a time.

Do not use `kubectl delete all --all`. It deletes every pod, Service, Deployment and HPA in the namespace, including things you did not mean to remove, and it still leaves behind objects such as ConfigMaps and ScaledObjects.

### Step 1: remove the ScaledObjects

```bash
kubectl delete scaledobject --all --ignore-not-found
```

Do this first, while KEDA is still running, so KEDA can remove the HPAs it created. `--ignore-not-found` stops the command failing when nothing is there.

### Step 2: remove the load generator and the forecaster

```bash
kubectl delete deployment load-ramp forecaster --ignore-not-found
kubectl delete service forecaster --ignore-not-found
kubectl delete configmap forecaster-code --ignore-not-found
kubectl delete serviceaccount forecaster --ignore-not-found
kubectl delete role read-pod-metrics --ignore-not-found
kubectl delete rolebinding forecaster-reads-metrics --ignore-not-found
```

These remove the traffic generator, the forecaster Deployment and Service, the ConfigMap that held `forecaster.py`, and the ServiceAccount, Role and RoleBinding the forecaster used.

### Step 3: uninstall KEDA

```bash
helm uninstall keda --namespace keda
kubectl delete namespace keda
```

`helm uninstall` removes the operator, the metrics adapter and the webhook pods. The second command deletes the empty `keda` namespace. If you never installed KEDA, `helm uninstall` prints an error, which is harmless.

### Step 4: remove KEDA's custom resource definitions

Helm usually leaves these behind when you uninstall. List them first:

```bash
kubectl get crd | grep keda
```

If that prints nothing, skip the next command. Otherwise delete them:

```bash
kubectl get crd -o name | grep keda.sh | xargs kubectl delete
```

After this, the cluster no longer knows the word ScaledObject.

### Step 5 (optional): remove the app

The steps above leave your `php-apache` app running. To remove it as well:

```bash
kubectl delete -f deployment.yaml -f service.yaml
```

### Check that the cluster is clean

```bash
kubectl get all
kubectl get scaledobject
helm list -A
kubectl get apiservice v1beta1.external.metrics.k8s.io
```

Expect only the built-in `kubernetes` Service from the first command, an error saying the server does not have the resource type `scaledobject`, no `keda` release in the Helm list, and `NotFound` for the apiservice. If anything else shows up, delete it by name.

### Reset between runs

Use these when you want to repeat a run without removing KEDA or the forecaster:

```bash
kubectl scale deployment load-ramp --replicas=0
kubectl delete scaledobject --all --ignore-not-found
kubectl scale deployment php-apache --replicas=1
```

They stop the load pods, remove the ScaledObject so no autoscaler is in control, and set the app back to one pod. Apply `keda-cpu.yaml` or `keda-predictive.yaml` again to start the next run.

### Last resort: reset the whole cluster

In Docker Desktop, open Settings, then Kubernetes, then choose Reset Kubernetes Cluster. This removes everything, including metrics-server. Before you start the lab again, reinstall metrics-server (Step 1 of the HPA handbook). Your YAML files are not affected, because they live in your folder and not in the cluster.
