# Vagrantfile for Docker Swarm (1 Manager + 1 Worker)
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"  # Ubuntu 20.04 LTS base image
  
  # Define manager node
  config.vm.define "manager" do |manager|
    manager.vm.hostname = "manager"
    manager.vm.network "private_network", ip: "192.168.56.10"
    manager.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 1
    end
    manager.vm.provision "file", source: "./stackdemo", destination: "$HOME/remote/stackdemo"
    manager.vm.provision "shell", inline: <<-SHELL
      # Install Docker
      apt-get update
      apt-get install -y apt-transport-https ca-certificates curl software-properties-common
      curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
      add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
      apt-get update
      apt-get install -y docker-ce docker-ce-cli containerd.io

      # Enable Docker
      systemctl enable docker
      systemctl start docker

      # Initialize Docker Swarm on manager
      docker swarm init --advertise-addr 192.168.56.10 > /vagrant/swarm_token.txt
      grep "docker swarm join" /vagrant/swarm_token.txt > /vagrant/join.sh
    SHELL
  end

  # Define worker node
  config.vm.define "worker" do |worker|
    worker.vm.hostname = "worker"
    worker.vm.network "private_network", ip: "192.168.56.11"
    worker.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 1
    end
    worker.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y apt-transport-https ca-certificates curl software-properties-common
      curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
      add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
      apt-get update
      apt-get install -y docker-ce docker-ce-cli containerd.io

      # Enable Docker
      systemctl enable docker
      systemctl start docker

      # Join Swarm (wait for manager to write join.sh)
      while [ ! -f /vagrant/join.sh ]; do sleep 2; done
      bash /vagrant/join.sh
    SHELL
  end
end
