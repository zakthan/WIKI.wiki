= Convert ppk to pem

* install PuttyTools

apt-get install putty-tools

* then run following command to generate pem file form ppk

puttygen server.ppk -O private-openssh -o server.pem  

server.pem file will be saved on same location