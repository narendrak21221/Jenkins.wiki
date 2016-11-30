sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins
sudo yum install java
sudo service jenkins start/stop/restart
sudo chkconfig jenkins on
 cat /var/lib/jenkins/secrets/initialAdminPassword--- use this password for login
1e0009348ff24121a4b587ecc417d7b7





 yum install git
   git ls-remote -h https://github.com/narendrak21221/devopslab.git HEAD
