* If the server is using a custom base directory, the managed deployments are stored in the BASE_DIR/data/content folder.
* There are three ways to deploy an application using a standalone server:

**The management console**

**The CLI**

**The file system deployer**


* A Comparison of domain.xml and host.xml
Both domain.xml and host.xml use a range of XML tags to specify their configuration options. Some of these tags appear in both files. The following table describes which tags appear in which file.-

Configuration Name	domain.xml	host.xml

extensions 	              D	H

system-properties	      D	H

paths	                      D	H

management	              D	H

profiles                      D	H

interfaces	              D	H

domain-controller	 	H

jvms	 	                H

servers	 	                H

socket-binding-groups	      D	 

server-groups	              D	 

deployments	              D	 

The settings in host.xml are combined with the settings in domain.xml to configure the host controller. **If the same setting appears in both files, the value in host.xml takes precedence.**

