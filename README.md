SONARQUBE INSTALLATION

AWS – LAUNCH INSTANCE
Instance type -m7i-flex.large
Config storage – 20
HTTP = 80
HTTPS = 443
SSH = 22 (open to only required IP)
Custom port = 9000
Commands:
# ssh -i [keyname.pem] [OSname]@[PublicIP_of_EC2Server]
Type- yes
# sudo apt update
# sudo apt upgrade -y
# sudo apt install -y openjdk-17-jdk
# java -version
# sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" /etc/apt/sources.list.d/pgdg.list'
# wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add –
# sudo apt install postgresql postgresql-contrib -y
# sudo systemctl enable postgresql
# sudo systemctl start postgresql
# sudo systemctl status postgresql
# psql -version
# sudo -i -u postgres
# createuser ddsonar
# psql
# ALTER USER ddsonar WITH ENCRYPTED password 'PASSWORD';
# CREATE DATABASE ddsonarqube OWNER ddsonar;
# GRANT ALL PRIVILEGES ON DATABASE ddsonarqube to ddsonar;
# \l
# \du
# \q
# exit
# sudo apt install zip -y
# sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.0.0.68432.zip
# sudo unzip sonarqube-10.0.0.68432.zip
# sudo mv sonarqube-10.0.0.68432 sonarqube
# sudo mv sonarqube /opt/
# sudo groupadd ddsonar
# sudo useradd -d /opt/sonarqube -g ddsonar ddsonar
# sudo chown ddsonar:ddsonar /opt/sonarqube -R
# sudo nano /opt/sonarqube/conf/sonar.properties
Type inside a terminal(bottom)
# sonar.jdbc.username=ddsonar
# sonar.jdbc.password=jan123
# sonar.jdbc.url=jdbc:postgresql://localhost:5432/ddsonarqube
Press x, y and enter
# sudo nano /opt/sonarqube/bin/linux-x86-64/sonar.sh
Type inside a terminal(top)
# RUN_AS_USER=ddsonar
Press x, y and enter
# sudo nano /etc/systemd/system/sonar.service
Type inside a terminal: (full)
# [Unit]
Description=SonarQube service
After=syslog.target network.target
[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=ddsonar
Group=ddsonar
Restart=always
LimitNOFILE=65536
LimitNPROC=4096
[Install]
WantedBy=multi-user.target
Press x, y and enter
# sudo systemctl enable sonar
# sudo systemctl start sonar
# sudo systemctl status sonar
Press q
# sudo nano /etc/sysctl.conf
Type inside a terminal: (bottom)
vm.max_map_count=262144
fs.file-max=65536
ulimit -n 65536
ulimit -u 4096
Press x, y and enter
# sudo reboot

commands:
# sudo su
# wget https://raw.githubusercontent.com/akshu20791/Deployment-script/refs/heads/main/jenkins.sh
# ls
# chmod 700 jenkins
# ./jenkins.sh
Open – http://public.ips:8080


Commands:
# sudo apt update
# sudo apt install openjdk-17-jdk -y
# java -version
# wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.91/bin/apache-tomcat-9.0.91.zip
Or
# wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.91/bin/apache-tomcat-9.0.91.zip
# sudo apt install unzip -y
# unzip apache-tomcat-9.0.91.zip
# cd apache-tomcat-9.0.91
# cd bin
# ls
# chmod +x *.sh
# ./startup.sh
Open – http://public.ips:8080



