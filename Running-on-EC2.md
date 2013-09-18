A guide to running eXpress-D on Amazon's Elastic Compute Cloud (EC2).

### Launch a Cluster
Setup an EC2 account on the [Amazon Web Services (AWS) website](http://aws.amazon.com/).

The `express-d/ec2-scripts` directory contains a copy of Spark's EC2 scripts that launches a cluster and sets up Spark and Hadoop HDFS on it. To actually launch the cluster, do:

    $ cd express-d/ec2-scripts
    $ ./spark-ec2 -k <keypair> -i <key-file> -s <num-slaves> -a <AMI> launch <cluster-name>

Where...

* `<keypair>` is the name of your EC2 keypair (i.e., the keypair filename without the `.pem` suffix).
* `<key-file>` is the private keypair file for the keypair.
* `<num-slaves>` is the number of slave instances to launch.
* `<cluster-name>` is the name to give to your cluster. This will be shown on the Spark WebUI.
* `<AMI>` is a pre-built machine image that has Spark, Hadoop, and eXpress-D.

Another optional, yet very useful, option is `-t <instance-type>`, which allows the user to specify what type of instances to launch (link to [Instance Types](http://aws.amazon.com/ec2/pricing) and [Instance Costs](http://aws.amazon.com/ec2/instance-types/instance-details/)).


### Running eXpress-D on the Cluster


### Provided (Simulated) Datasets