# Vagrantfile
VAGRANTFILE_API_VERSION = "2"

# Общие настройки для всех ВМ
def configure_vm(vm, name, ip, memory, cpus, host_ssh_port, host_http_port, host_https_port)
  vm.vm.box = "ubuntu/jammy64"
  vm.vm.hostname = name
  vm.vm.network "private_network", ip: ip
  vm.vm.network "forwarded_port", guest: 22, host: host_ssh_port, host_ip: "0.0.0.0", id: "ssh"
  vm.vm.network "forwarded_port", guest: 80, host: host_http_port, host_ip: "0.0.0.0"
  vm.vm.network "forwarded_port", guest: 443, host: host_https_port, host_ip: "0.0.0.0"
  
  vm.vm.provider "virtualbox" do |vb|
    vb.memory = memory
    vb.cpus = cpus
  end
end

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.ssh.insert_key = false
  config.ssh.private_key_path = "C:/Users/glel/.vagrant.d/insecure_private_keys/vagrant.key.rsa"
  config.ssh.forward_agent = true 
  config.vm.define "worker1" do |worker1|
    configure_vm(worker1, "worker1", "192.168.56.9", 2048, 2, 2222, 8080, 8443)
  end
  config.vm.define "worker2" do |worker2|
    configure_vm(worker2, "worker2", "192.168.56.11", 2048, 2, 2200, 8081, 8444)
  end
  config.vm.define "control1" do |control1|
    configure_vm(control1, "control1", "192.168.56.12", 4096, 2, 2201, 8082, 8445)
  end
  config.vm.define "gitlab" do |gitlab|
    configure_vm(gitlab, "gitlab", "192.168.56.13", 8192, 2, 2210, 8083, 8446)
  end

end