![eXpress-D](http://bio.math.berkeley.edu/eXpress/img/logo_d.png)

In eXpress-D, we've implemented a distributed EM solution to the fragment assignment problem using [Spark](http://spark.incubator.apache.org/), a data analytics framework that can scale by leveraging compute clusters within datacenters - "the cloud".  eXpress-D is based on the model of [eXpress](http://bio.math.berkeley.edu/eXpress), but has better accuracy due to its use of the batch EM for optimization.

The selections below offer guides to running eXpress-D locally and on EC2. More advanced users can check out the tuning and configuration guides, which document eXpress-D, Spark, and JVM parameters that can be used to optimize eXpress-D performance.

[User Documentation](wiki#user-documentation) | [More Information](wiki#more-information)

## User Documentation
All issues and source code is monitored through GitHub (i.e commits, pull requests). For any questions about these guides, or eXpress-D in general, you can post on the [eXpress users group](https://groups.google.com/forum/#!forum/express-users).

[Setting Up and Running eXpress-D](https://github.com/adarob/express-d/wiki/Setting-Up-and-Running-eXpressD)

[[Running on EC2]]: Launch EC2 clusters and run eXpress-D on them.

[[Notes on Configuration and Tuning]]

## Publications
Roberts A (2013). **Ambiguous fragment assignment for high-throughput sequencing experiments**. _EECS Department, University of California, Berkeley_. [[link](http://www.eecs.berkeley.edu/Pubs/TechRpts/2013/EECS-2013-177.pdf)]

Roberts A, Feng H, and Pachter L (2013). **Fragment assignment in the cloud with eXpress-D**. _BMC Bioinformatics_. [[link](http://www.biomedcentral.com/1471-2105/14/358)]

Roberts A (2013). **Thesis: Ambiguous fragment assignment for high-throughput sequencing experiments**. _EECS Department, University of California, Berkeley_. [[link](http://www.eecs.berkeley.edu/Pubs/TechRpts/2013/EECS-2013-177.html)]

Roberts A and Pachter L (2013). **Streaming fragment assignment for real-time analysis of sequencing experiments**. _Nature Methods_. [[link](http://dx.doi.org/10.1038/nmeth.2251)]