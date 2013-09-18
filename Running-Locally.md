There are only two requirements to running eXpress-D: sources for eXpress-D and Spark. eXpress-D is compatabile with Spark-0.7.X sources that can be found on the Spark [Downloads page](http://spark.incubator.apache.org/downloads.html).

To get eXpress-D sources, use `git clone`.

    $ git clone git://github.com/adarob/express-d express-d

Program flags and properties that can be customized are in the `express-d/config` directory. To start, copy the `express-d/config/config.py.template` file to create a new `express-d/config/config.py` file.

    $ cd express-d
    $ cp config/config.py.template config/config.py
