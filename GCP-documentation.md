To see how to set up your own copy of our google cloud setup see Michel Vasconcelos's amazing `infra` directory. This doc was used at the beginning to quickly get a working setup of VMs and DBs.

# Compute Engine
https://console.cloud.google.com/compute/instances?project=engineeringlab
## VMs
So far created two machines in us-east1 (I originally picked this region as you get free f1 instances, but those are way too small for mlflow so can easily change to a better region. Don’t think there’s one that suits all of us though)  
- Mlflow-1 designed to run the mlflow server
- Compute-1 designed to run a training job (slowly)  

I will create a gpu instance once they increase my gpu quotas, waiting to hear back from them
Now have one machine in us-central1
- Serve-2 designed to run the torchserve server
## SSH
If you want to SSH to a machine, you just need to add your public key here: https://console.cloud.google.com/compute/metadata/sshKeys?project=engineeringlab  
Whatever username shows up when you paste it in (the username when you created the keypair on your computer) will be automatically available on any of the VMs, even ones already created.   
E.g I added my public key, showed me my username was john, and I was immediately able to SSH into the public ip address.
## Firewall
I first added a “Network Tag” to the “mlflow-1” VM: “mlflow-server”  
I then added this firewall rule to allow access on port 5000 for mlflow, targeting the network tag above.  
Added a “Network Tag” to the “serve-2” VM: “torchserve”  
I then added this firewall rule to allow access on port 8080 for torchserve inference, targeting the network tag above.
## IP
Reserved static ips for mlflow and serve VMs to help with testing: https://console.cloud.google.com/networking/addresses/list?project=engineeringlab
# Storage
https://console.cloud.google.com/storage/browser?project=engineeringlab
## Bucket
Created this bucket in us-east1 https://console.cloud.google.com/storage/browser/mlflow-registry-engineeringlab;tab=objects?forceOnBucketsSortingFiltering=false&project=engineeringlab&prefix=&forceOnObjectsSortingFiltering=false
## Service account
Created this service account https://console.cloud.google.com/identity/serviceaccounts/details/112487998219927323636;edit=true?previousPage=%2Fapis%2Fcredentials%3Fproject%3Dengineeringlab&project=engineeringlab  
Generated a key and downloaded it as json, which you can use for uploading artifacts to GCP from your machines.  
In the permissions tab of the bucket above, gave this account object access
# SQL
https://console.cloud.google.com/sql/instances/data-1/overview?project=engineeringlab  
Created postgresql instance in us-east1
Password has been sent in channel.
## Firewall
These dbs reject all connections by default. 
Added a rule to allow the ip address of the mlflow-1 server
