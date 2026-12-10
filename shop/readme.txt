
The four services
Service	Port	What it does
frontend	8080	Shows the product page. POST /checkout places an order.
orders	8000	The orders API. POST /orders creates an order, GET /orders/<id> reads one, GET /health returns OK.
payment	8001	POST /pay charges the order.
postgres	5432	The database where orders are saved.
frontend, orders and payment are small Python Flask applications. postgres is the PostgreSQL database.


All the code and files are in one Git repository, https://github.com/Esc-Bash/observability-lab. These are the folders you will use:

app/ - the code of each service, for example app/orders/app.py
k8s/shop/ - the Kubernetes files that deploy the shop
k8s/monitoring/ - the files for Prometheus, Grafana and other tools, used in later topics
scripts/ - helper scripts

The helper scripts
Three scripts in the scripts/ folder help you practise:

scripts/shop-load.sh N sends N checkouts to the shop on http://127.0.0.1:8080, so that the services have traffic.
scripts/break.sh <name> creates a problem on purpose. slow-db makes the database query in the orders API slow (about 2 seconds). payment-errors makes the payment service fail about 30% of requests.
scripts/fix.sh <name> removes the problem again.

cd /root/observability-shop
bash scripts/shop-load.sh 20

kubectl apply -f k8s/shop/frontend.yaml
kubectl apply -f https://raw.githubusercontent.com/Esc-Bash/observability-lab/main/k8s/shop/frontend.yaml
kubectl apply -f k8s/shop/

kubectl get pods -n shop
kubectl logs -n shop deploy/orders
kubectl describe pod -n shop orders-5b8f7c9d6-p4wzn

kubectl -n shop rollout status deploy/orders --timeout=180s
Waiting for deployment "orders" rollout to finish: 0 of 1 updated replicas are available...
deployment "orders" successfully rolled out

kubectl -n shop port-forward svc/frontend --address 0.0.0.0 8080:8080

systemd-run --setenv=KUBECONFIG=/root/.kube/config --unit pf-frontend -p Restart=always -p RestartSec=3 kubectl -n shop port-forward svc/frontend --address 0.0.0.0 8080:8080 ; systemctl status pf-frontend

systemctl stop pf-frontend
systemctl reset-failed pf-frontend

git clone https://github.com/Esc-Bash/observability-lab /root/observability-shop
cd /root/observability-shop
ls


kubectl apply -f k8s/shop/
kubectl -n shop rollout status deploy/orders --timeout=180s
kubectl get pods -n shop
NAME                        READY   STATUS    RESTARTS   AGE
frontend-7d9c6b5f4d-x2kq8   1/1     Running   0          95s
orders-5b8f7c9d6-p4wzn      1/1     Running   0          95s
payment-6c4d8b7f5-t7hjm     1/1     Running   0          95s
postgres-7f6b9c8d4-9mxlv    1/1     Running   0          95s

curl -s -o /dev/null -w '%{http_code} %{time_total}\n' http://127.0.0.1:8080/



code:
root@escbash-lab:~# systemd-run --setenv=KUBECONFIG=/root/.kube/config 
--unit pf-frontend -p Restart=always -p RestartSec=3 kubectl -n shop po
rt-forward svc/frontend --address 0.0.0.0 8080:8080
Running as unit: pf-frontend.service; invocation ID: eee05ad6444143d5a403501ad0100b1e
root@escbash-lab:~# ^C



Run the load script scripts/shop-load.sh from the folder /root/observability-shop and send at least 50 checkouts.
Read the logs of the frontend pod in the namespace shop. You see one line for every POST /checkout request.
root@escbash-lab:~/observability-shop/scripts# ./shop-load.sh 50
sent 50 checkouts: 50 OK, 0 failed
root@escbash-lab:~/observability-shop/scripts# 

root@escbash-lab:~/observability-shop/scripts# kubectl logs -n shop deploy/frontend |grep POST|tail -n 5
2026-12-08 12:22:57,832 INFO werkzeug 127.0.0.1 - - [08/Dec/2026 12:22:57] "POST /checkout HTTP/1.1" 200 -
2026-12-08 12:22:57,890 INFO werkzeug 127.0.0.1 - - [08/Dec/2026 12:22:57] "POST /checkout HTTP/1.1" 200 -
2026-12-08 12:22:57,953 INFO werkzeug 127.0.0.1 - - [08/Dec/2026 12:22:57] "POST /checkout HTTP/1.1" 200 -
2026-12-08 12:22:58,028 INFO werkzeug 127.0.0.1 - - [08/Dec/2026 12:22:58] "POST /checkout HTTP/1.1" 200 -
2026-12-08 12:22:58,086 INFO werkzeug 127.0.0.1 - - [08/Dec/2026 12:22:58] "POST /checkout HTTP/1.1" 200 -
root@escbash-lab:~/observability-shop/scripts# 

============================================================================================================
Instrumentation:

Instrumentation produces the data. Tools like Prometheus, Loki and Jaeger only collect, store and show it. If the application is not instrumented, these tools have nothing to show.


Logging enabled for time taken between save order and payment. 
def create_order():
    start = time.time()
    REQUESTS.inc()                          # metric: count the request
    order = save_order(request.json)
    charge_payment(order["id"], order["amount"])
    DURATION.observe(time.time() - start)   # metric: time taken
    log.info("order created", extra={"order_id": order["id"]})  # log
    return order, 201


Where to add instrumentation
You do not add instrumentation to every line. The useful places are:

Where a request enters the service, for example the handler of POST /orders.
Where the service calls something outside itself: the database, another service such as payment, or an external API.
Where an important business event happens, for example an order is created or a payment fails.

There are two ways to add instrumentation:
1. you write the code yourself, or a 
2. tool adds it for you.

Manual instrumentation - you write code to measure 
automatic : opentelemetry. 

In automatic instrumentation, a tool adds the instrumentation for you, without changes to your own code. For a Python Flask application, the OpenTelemetry tool opentelemetry-instrument starts the application and wraps Flask, the HTTP client and the database driver:

 Instrumentation is the code that makes an application produce telemetry data: metrics, logs and traces. An application does not produce this data by itself. Somebody has to add code that counts requests, measures time and writes log lines.


command to record incoming request, outgoing http or database call is recorded.
opentelemetry-instrument python app.py  - 


	                                                Manual	                Automatic
Code changes	                                    Yes	                    No
Measures HTTP requests and database calls	        Yes, if you write it	Yes
Measures business events (orders created, amount)	Yes	                    No
Effort	                                            More	                Less

Which one to use
Data	Library or agent	Used in topic
Request count and latency of the orders API	Library: prometheus_client	07
CPU, memory and disk of the machine	Agent: node_exporter	08
Logs of all pods	Agent: Grafana Alloy	13
Traces of every request	Agent: opentelemetry-instrument, plus the SDK for custom spans	17


The RED method tells you what to measure for any service that receives requests, such as an API. For every service, measure three things:

Rate - how many requests the service gets per second
Errors - how many of those requests fail
Duration - how long each request takes
RED for the orders API
Metric	Example value	What it tells you
Rate	25 requests per second on POST /orders	How busy the service is
Errors	1.5% of requests return status 500	Are users getting failures
Duration	95% of requests finish in under 300 ms	Are users waiting too long

The USE method tells you what to measure for a resource: CPU, memory, disk, network, or a pool such as database connections. For every resource, measure three things:

Utilization - how much of the resource is busy, in percent
Saturation - how much work is waiting because the resource is full
Errors - how many operations on the resource failed



USE for the shop
Resource	Utilization	Saturation	Errors
CPU of the machine	CPU is 85% busy	6 processes waiting for CPU (load average)	-
Memory	5.1 GB of 6 GB used	Memory pages being swapped	Pods killed with OOMKilled
Disk	Disk is 92% full	Disk reads and writes waiting in a queue	Disk read and write errors
Postgres connections	18 of 20 connections in use	Requests waiting for a free connection	Connection failures

Utilization alone can mislead you. A CPU at 100% is fine if nothing is waiting. When saturation goes up, requests start to wait, and users feel it as higher duration.

Method	Used for	Example
RED	Services that handle requests	orders API, payment, frontend
USE	Resources	CPU, memory, disk, database connections

Mapping TASK for each definition of order app
db(),duration
save_order(product_id, amount),errors
set_status(order_id, status),errors
charge_payment(order_id, amount),duration
create_order(),duration
get_order(order_id),rate
health(),errors


Metrics:
demo_http_requests_total{path="/work",status="500"} 37
Part	Example	Meaning
Name	demo_http_requests_total	What is measured
Labels	path="/work",status="500"	Extra details that split the metric
Value	37	The number at this moment


example: 
# HELP sample_queue_size Number of jobs waiting in the queue.
# TYPE sample_queue_size gauge
sample_queue_size 7


sample_jobs_processed_total 1534
By convention, the name of a counter ends with _total.
counter can never go down if it goes down then it means its restarted.. 

What a gauge is used for  (Things that can go down , gauge)
Use a gauge for anything that is a current amount:
1. Memory used by a pod, in bytes
2. Number of requests being handled right now: demo_in_progress_requests
3. Number of jobs waiting in a queue
4. Temperature, disk space free, number of open connections

counter - thing that can only increase like alerts use counter... 

Metric	Type	Why
Total requests served	Counter	It only goes up
Memory used by a pod	Gauge	It goes up and down
Total failed payments	Counter	It only goes up
Orders being processed now	Gauge	It goes up and down


Understanding logs:
# HELP sample_job_duration_seconds Time taken to process one job.
# TYPE sample_job_duration_seconds histogram
sample_job_duration_seconds_bucket{le="0.1"} 120
sample_job_duration_seconds_bucket{le="0.5"} 310
sample_job_duration_seconds_bucket{le="1.0"} 370
sample_job_duration_seconds_bucket{le="2.0"} 392
sample_job_duration_seconds_bucket{le="5.0"} 399
sample_job_duration_seconds_bucket{le="+Inf"} 400
sample_job_duration_seconds_sum 168.4
sample_job_duration_seconds_count 400


310 means less than of equal to 0.5 secs 310 jobs got completed. 
168.4 is the total number of seconds taken by all jobs.. 
count is the total number of jobs completed within infinity times.. 

so average time can be calculated as 168/400 = 0.42 seconds. 

# TYPE demo_http_requests_total counter
demo_http_requests_total{path="/",status="200"} 812
demo_http_requests_total{path="/work",status="200"} 455
demo_http_requests_total{path="/work",status="500"} 37


CARDINALITY:   labels multiplier. possible outcome.. 
The number of time series a metric creates is its cardinality.

Labels	Values	Time series
method	2 (GET, POST)	2
method, status	2 x 5	10
method, status, endpoint	2 x 5 x 3	30
method, status, user_id	2 x 5 x 100,000	1,000,000
A histogram multiplies this again by the number of buckets plus two (_sum and _count).


user_id, order_id, email address or full URL with an ID in it, creates a new time series for every value. This is called high cardinality , can load prometeus and cause slowness.. 

Good labels have a small, fixed set of values:
Good: 		method, status, endpoint="/orders/<id>", service
Bad: 		user_id, order_id, email, endpoint="/orders/4812"


port forwrd for task:
systemd-run --setenv=KUBECONFIG=/root/.kube/config --unit sample-exporter-pf -p Restart=always -p RestartSec=3 kubectl port-forward svc/sample-exporter --address 127.0.0.1:9200 ; systemctl status sample-exporter-pf


TASK:
kubectl apply -f https://raw.githubusercontent.com/Esc-Bash/observability-lab/main/demo/exporter.yaml
kubectl rollout status deploy/sample-exporter --timeout=180s
systemd-run --setenv=KUBECONFIG=/root/.kube/config --unit sample-exporter-pf -p Restart=always -p RestartSec=3 kubectl port-forward svc/sample-exporter --address 127.0.0.1 9200:9200
curl -s http://127.0.0.1:9200/metrics > /root/observability/exporter-metrics.txt
grep '^# TYPE' /root/observability/exporter-metrics.txt


================prometheus client======================================
prometheus_client is the official Python library for Prometheus metrics.

example of metric created for SHOPPING APP:
from prometheus_client import Counter, Histogram, Gauge

REQUESTS = Counter(
    "orders_requests_total",
    "Total HTTP requests handled by the orders API",
    ["method", "endpoint", "status"],
)
LATENCY = Histogram(
    "orders_request_duration_seconds",
    "Time taken to handle one request",
    ["endpoint"],
)
IN_PROGRESS = Gauge(
    "orders_in_progress",
    "Requests the orders API is handling right now",
)


Type		Method							Example
Counter		.inc() adds 1					REQUESTS.labels("POST", "/orders", "201").inc()
Histogram	.observe(x) records one value	LATENCY.labels("/orders").observe(0.042)
Gauge		.inc(), .dec(), .set(x)			IN_PROGRESS.inc()

Prometheus server - reads the metrics from every target and saves them.
Time series database (TSDB) - stores each series as a list of (time, value) pairs on the disk of the Prometheus pod.
PromQL - the query language. You learn it in topic 09.
Web UI - a page on port 9090 where you run queries and see the state of every target.
Exporters - small programs that expose metrics for software you cannot change, such as node_exporter for the machine.
Alertmanager - sends alerts. You install it in topic 11.


Pull, not push
Prometheus pulls. Every 15 seconds (the scrape interval) it sends an HTTP GET request to the /metrics path of each target and reads the text you saw with curl. This is called a scrape. The orders API does not send anything to Prometheus. It only answers when Prometheus asks.

Because Prometheus pulls, it knows at once when a target does not answer. You will use this in the lesson on targets and the up metric.

Install Prometheus:
root@escbash-lab:~# cd /root/observability-shop
kubectl apply -f k8s/monitoring/prometheus/
kubectl -n monitoring rollout status deploy/prometheus --timeout=180s
namespace/monitoring created
configmap/prometheus-config created
deployment.apps/prometheus created
service/prometheus created
Waiting for deployment "prometheus" rollout to finish: 0 of 1 updated replicas are available...
deployment "prometheus" successfully rolled out
root@escbash-lab:~/observability-shop# systemd-run --setenv=KUBECONFIG=/root/.kube/config --unit pf-prometheus -p Restart=always -p RestartSec=3 kubectl -n monitoring port-forward svc/prometheus --address 0.0.0.0 9090:9090
curl -s --max-time 5 http://127.0.0.1:9090/-/ready
Running as unit: pf-prometheus.service; invocation ID: 49041afbade442da9d1c1717fafbed93
root@escbash-lab:~/observability-shop# 


sample config to pyll metrics added in prometheus.yaml file:
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
  - job_name: orders
    static_configs:
      - targets: ["orders.shop:8000"]

scrape_interval - how often every target is scraped.
scrape_configs - the list of jobs. A job is a group of targets of the same kind, with a job_name.
static_configs and targets - the addresses to scrape, written as host:port. Prometheus adds the path /metrics by default. Another path can be set with metrics_path.
The first job scrapes Prometheus itself, because Prometheus also exposes its own metrics.

Prometheus runs in the namespace monitoring, and the orders API runs in the namespace shop. Inside the cluster a Service is reachable as <service>.<namespace>, so the target for the orders API is orders.shop:8000.

load conigmap:
root@escbash-lab:~/observability-shop# kubectl -n monitoring get configmap prometheus-config -o yaml

i added orders scrape entry in prometheus.yaml file
    scrape_configs:
    - job_name: orders
      scrape_interval: 15s
      static_configs:
        - targets: ["orders.shop:8000"]

add namespace shop since prometheusis  in monitoring namespace. 
orders_requests_total{endpoint="/orders", instance="orders.shop:8000", job="orders", method="POST", status="201"} 20
deploy promethreus aagain with changes above.. 
SUCESS then run 
root@escbash-lab:~/observability-shop/k8s/monitoring/prometheus# curl -s --max-time 5 http://127.0.0.1:9090/api/v1/targets | jq -r '.data.activeTargets[] | "\(.labels.job) \(.health) \(.lastError)"'
prometheus up 
root@escbash-lab:~/observability-shop/k8s/monitoring/prometheus#

root@escbash-lab:~/observability-shop# curl -s --max-time 5 http://127.0.0.1:9090/api/v1/targets | jq -r '.data.activeTargets[] | "\(.labels.job) \(.health)"'
orders up
payment down
prometheus up
root@escbash-lab:~/observability-shop# ^C

add simuilary node exporter as jo under prometheus

run:
kubectl -n shop rollout restart deployment/prometheus && \
kubectl -n shop rollout status deployment/prometheus && \
sleep 15

root@escbash-lab:~/observability-shop# curl -s --max-time 5 http://127.0.0.1:9090/api/v1/targets | jq -r '.data.activeTargets[] | "\(.labels.job) \(.health)"'
node up
orders up
payment down
prometheus up
root@escbash-lab:~/observability-shop# 


WORKING PAGE:
https://vm-kqwuhd5d.labs.escbash.com:9090/targets


PROMQL:

PromQL is the query language of Prometheus. You type it on the Query page of the Prometheus UI, and Grafana and alert rules use the same language.

orders_requests_total{endpoint="/orders", instance="orders.shop:8000", job="orders", method="POST", status="201"}  57




WORKED.. 
NODE EXPORTER
node_exporter is a small program that reads the machine numbers from files such as /proc/meminfo and /proc/stat, and exposes them on port 9100.

Metric								Type	What it measures
node_cpu_seconds_total				counter	CPU time spent in each mode (idle, user, system)
node_memory_MemAvailable_bytes		gauge	Memory that is still free to use
node_filesystem_avail_bytes			gauge	Free disk space on each filesystem
node_network_receive_bytes_total	counter	Bytes received on each network interface
node_load1							gauge	Load average over 1 minute

A DaemonSet runs one pod on every node of the cluster. node_exporter must run on each machine it measures, so it is a DaemonSet.


==========================INSTANT Vector and Vector Range======================
PROMQL 
PromQL is the query language of Prometheus. You type it on the Query page of the Prometheus UI, and Grafana and alert rules use the same language.

metric name:
orders_requests_total
orders_requests_total{endpoint="/orders"}
orders_requests_total{endpoint="/orders", status!="201"}
orders_requests_total{status=~"5.."}


Return Instant Vector:
orders_requests_total{endpoint="/orders", instance="orders.shop:8000", job="orders", method="POST", status="201"}  57

Range Vector:
Add a time range in [] and you get a range vector: for each series, all the samples in that range. With a 15 second scrape interval, [1m] gives about four samples per series:
Units are s, m, h and d, for example [30s] or [5m]. A range vector cannot be drawn on a graph. You pass it to a function such as rate(), which turns it back into an instant vector. 

Running a query with curl
curl -s --max-time 5 -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=orders_requests_total{endpoint="/orders"}' | jq '.data.resultType, (.data.result | length)'
"vector"
1

- | jq '.data.resultType, (.data.result | length)'

requests in json format
curl -s --max-time 5 -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$(cat /root/observability/first-query.txt)" | jq .


A counter only goes up
orders_requests_total is a counter. It goes up with every request and goes back to zero only when the orders pod restarts. If you draw it on a graph, you see a line that always rises. A value of 5000 does not tell you if the shop got those requests in the last minute or in the last week.

What you want to know is how fast the counter grows: requests per second.


How get numbers ???
RATE
What rate() does
rate() takes a range vector of a counter and returns the average increase per second over that range:
rate(orders_requests_total{endpoint="/orders"}[5m])  -----------rate per 5 mins.
cuurent time to 5m previous how much was increased in counter value divide it by 5 min(convert to seconds)
(COunter_time2 - Counter_time2)/5 *60 
(1500-1200)/300

For graph choose the right time range. 1m min becomes too flickering and 5 min can be just smoothline


INCREASE:
increase(orders_requests_total{endpoint="/orders"}[5m]) - diff change in 5 min interval

when:
{endpoint="/orders", method="POST", status="201"}          0.92
{endpoint="/orders", method="POST", status="502"}          0.05
{endpoint="/orders/<order_id>", method="GET", status="200"} 0.31
{endpoint="/health", method="GET", status="200"}           0.20


SUM and SUMBY
sum(rate(orders_requests_total[5m]))
1.48

sum by (endpoint) (rate(orders_requests_total[5m]))
0.97    === > by endpoint /orders. so /orders/<order_id> gets skipped. 

final SUMBY for each endpoint becomeS:
{endpoint="/orders"}            0.97
{endpoint="/orders/<order_id>"} 0.31
{endpoint="/health"}            0.20


Other aggregate functions:
Function	Returns
sum			the total of the values
avg			the average
max, min	the largest or smallest value
count		how many series there are

p95 (the 95th percentile) is the time under which 95% of requests finish
example: If the p95 latency of /orders is 0.4 seconds, then 95 out of 100 requests took 0.4 seconds or less, and 5 took longer.
why p95 needed. cases where 95% of requsts take 02 seconds and only 5% requests take 100 secs it can alter average hence p95 helps to make decisions there..

Buckets and the le label
orders_request_duration_seconds_bucket{endpoint="/orders",le="0.05"}  40
orders_request_duration_seconds_bucket{endpoint="/orders",le="0.1"}   85
orders_request_duration_seconds_bucket{endpoint="/orders",le="0.25"}  96
orders_request_duration_seconds_bucket{endpoint="/orders",le="0.5"}   99
orders_request_duration_seconds_bucket{endpoint="/orders",le="+Inf"} 100

Histogram Quantile:
histogram_quantile(0.95,
  sum by (le) (rate(orders_request_duration_seconds_bucket{endpoint="/orders"}[5m])))

histogram_quantile(0.95, ...) - finds the bucket where 95% is reached and estimates the value inside it. The result is in seconds, for example 0.21.

Average Latency:
rate(orders_request_duration_seconds_sum[5m]) / rate(orders_request_duration_seconds_count[5m])

ERROR RATE:
error rate = failed requests per second / all requests per second
Selecting the failed requests
A failed request is one with a 5xx status: 500, 502, 503 and so on. The status label holds the code as text, so you match it with =~:
sum(rate(orders_requests_total{status=~"5.."}[5m]))
Dividing two queries:
sum(rate(orders_requests_total{status=~"5.."}[5m])) / sum(rate(orders_requests_total[5m]))    multiple it by 100 give error rate in percentage. 


















