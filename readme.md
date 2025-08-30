# detection of malicious of packet behaviour in iot networks

This project Aims to find the malicious or normal packets using ensemble lerning (stacking and voting methods are applied for final decision of each models).The dataset used here is IOT_23(Which has network traffic data with benign/malicious labels)

# Features

ts- Timestamp when the connection was recorderd
uid- Unique Identifier for each network connection
id.org*h - Orgin(Source) Ip address
id.resp_h - Destination (response) Ip address
id.org_p - Orgin(Source) port(application) address
id.resp* - Destination (response) port(application) address
proto- Protocal used (TCP,UDP)
service- Type of service (dns, http)
duration - How long the connection lasted
orig_bytes - Bytes sent from the source
resp_bytes - Bytes sent by destination
conn_state- Connection Status S0 (connection attempt seen, no reply), SF (connection established and finished)
local_orig -Whether origin is from local network
local_resp - Whether responder is from local network
missed_bytes - Bytes missed during Capture
history - Sequence of packets exchanged
orig_ip_bytes - Total bytes in IP packets from origin
resp_pkts - Numberof packets sent by responder
label - Class Label(Benign or malicious )

# Preprocessing steps

Converted Categorical features (proto,conn_state,history,label) into numerical_values

Splitting ofip addresses into numericparts (IP1,IP2..) for source and (ip1,ip2..) for destination

Removed non-informative metadata(ts,uid,service)

# Corelation Analysis

Based on Corelation analysis , Highly related features are selected .

id.orig_p (origin port)
id.resp_p (destination port)
proto
conn_state
history
label
IP1,IP2,IP3
the IP/ip are soruce/Destination ip addressesssplitted into 4 parts as IP1,IP2...
and some are removed for having same coreelation so no need to keep both.

# Machine learning Models

Gaussian Naive Bayes (GNB)
Bernoulli Naive Bayes (BNB)
Decision Tree (DT)
Random Forest (RF)
AdaBoost
Bagging Classifier (BgC)
Extra Trees Classifier (ETC)
Gradient Boosted Decision Trees (GBDT)
XGBoost (XGB)

The output of each model is then combined into a list of columns then pplied stacking ,voting tomake final decision (benign/malicious)

# Results and metrics

The metrics used to determine the performance of the model is

Accuracy → How many predictions the model got right overall.
Precision → Of all packets predicted as malicious, how many were actually malicious.
Recall → Of all actual malicious packets, how many the model correctly found.
F1-Score → A balance between Precision and Recall in one number.
Matthews Correlation Coefficient (MCC) → How well the model did across both classes (good for imbalanced data).
Cohen’s Kappa → How much better the model is compared to random guessing.
Log Loss → How confident the model is in its predictions (lower is better).
AUC (Area Under Curve) → How well the model separates malicious vs normal packets.

Based on the results the suggested models are XGB and BGC having accuracy , mcc and auc curves.
