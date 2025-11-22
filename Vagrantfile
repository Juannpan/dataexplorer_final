Vagrant.configure("2") do |config|
  
  # Máquina 1: Servidor Web (Nginx)
  config.vm.define "web" do |web|
    web.vm.box = "ubuntu/jammy64"
    web.vm.hostname = "web-server"
    
    # Configuración de recursos
    web.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
      vb.name = "web-server"
    end
    
    # Configuración de red
    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.network "forwarded_port", guest: 80, host: 8080
    
    # Provisionamiento específico para web
    web.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/playbook.yml"
      ansible.groups = {
        "web_servers" => ["web"],
        "monitoring_servers" => ["monitoring"]
      }
      ansible.limit = "web_servers"
      ansible.extra_vars = {
        ansible_ssh_private_key_file: '/home/juannpan/Documentos/Sistemas Operativos/final_project/.vagrant/machines/web/virtualbox/private_key'
      }
    end
  end

  # Máquina 2: Servidor de Monitoreo (Prometheus + Grafana)
  config.vm.define "monitoring" do |mon|
    mon.vm.box = "ubuntu/jammy64"
    mon.vm.hostname = "monitoring-server"
    
    # Configuración de recursos
    mon.vm.provider "virtualbox" do |vb|
      vb.memory = 2048
      vb.cpus = 2
      vb.name = "monitoring-server"
    end
    
    # Configuración de red
    mon.vm.network "private_network", ip: "192.168.56.11"
    mon.vm.network "forwarded_port", guest: 9090, host: 9090  # Prometheus
    mon.vm.network "forwarded_port", guest: 3000, host: 3000  # Grafana
    
    # Provisionamiento específico para monitoring
    mon.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/playbook.yml"
      ansible.groups = {
        "web_servers" => ["web"],
        "monitoring_servers" => ["monitoring"]
      }
      ansible.limit = "monitoring_servers"
      ansible.extra_vars = {
        ansible_ssh_private_key_file: '/home/juannpan/Documentos/Sistemas Operativos/final_project/.vagrant/machines/monitoring/virtualbox/private_key'
      }
    end
  end

  # Configuración global para todas las máquinas
  config.vm.synced_folder ".", "/vagrant", disabled: false
  
  # Configuración del proveedor VirtualBox global
  config.vm.provider "virtualbox" do |vb|
    vb.gui = false
    vb.check_guest_additions = false
  end
end
