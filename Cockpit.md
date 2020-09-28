How to configure, install, and get everything right with Cockpit:
* First we have to install the repository: _sudo yum -y install cockpit_
* Start and enable the program: _systemctl start cockpit_, and then _systemctl enable cockpit.socket_
* Configure the firewall: _sudo firewall-cmd --add-service=cockpit --permanent_, and then reload, _firewall-cmd --reload_

NOTE: It's important to note that Cockpit doesn't come with Cockpit-Dashboard auto-installed. You will have to do that with the following command: 
* _sudo yum install cockpit cockpit-dashboard_
* _sudo systemctl restart cockpit.socket_