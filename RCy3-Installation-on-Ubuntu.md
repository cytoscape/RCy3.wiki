For noble souls running Ubuntu, here are the steps I went through with
a clean install:

* Install Java 8 using apt (https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04)

* Add a key to verify R installs (https://cran.r-project.org/bin/linux/ubuntu/README.html#secure-apt)

* Install R (make sure it's 3.5!) via apt (https://cran.r-project.org/bin/linux/ubuntu/README.html#installation)

* Add a key to verify R Studio installs (https://www.rstudio.com/code-signing/)

Now, install the following components, which are needed, or RCy3 won't
be able to install:

```
sudo apt-get install libssl-dev
sudo apt-get install git
sudo apt-get install libcurl4-openssl-dev
sudo apt-get install libxml2-dev
```

Finally, Cytoscape's Karaf complains if JAVA_HOME isn't set, even if
java is in the PATH. I added these lines to my .bashrc in my home
directory:

```
PATH=$PATH:/usr/bin/java:/usr/bin/pkg-config
JAVA_HOME=/usr/lib/jvm/default-java
export JAVA_HOME
```