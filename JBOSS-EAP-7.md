* If the server is using a custom base directory, the managed deployments are stored in the BASE_DIR/data/content folder.
* There are three ways to deploy an application using a standalone server:

**The management console**

**The CLI**

**The file system deployer**


* A Comparison of domain.xml and host.xml
Both domain.xml and host.xml use a range of XML tags to specify their configuration options. Some of these tags appear in both files. The following table describes which tags appear in which file.-

Configuration Name	domain.xml	host.xml

extensions 	              x	x

system-properties	      x	x

paths	                      x	x

management	              x	x

profiles                      x	x

interfaces	              x	x

domain-controller	 	x

jvms	 	                x

servers	 	                x

socket-binding-groups	      x	 

server-groups	              x	 

deployments	              x	 

