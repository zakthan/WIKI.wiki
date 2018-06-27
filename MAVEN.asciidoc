= Build maven internal network

*  export MAVEN_OPTS="-Dhttps.proxyHost="oteproxysrv.ote.gr" -Dhttps.proxyPort=8080 -Dhttp.proxyHost="oteproxysrv.ote.gr" -Dhttp.proxyPort=8080"
* export JAVA_HOME=/home/azakop/jdk-9.0.4
* export PATH=$JAVA_HOME/bin:$PATH
* Trust any certificate needed in java cacert
*  ./mvnw clean package -DskipTests=true