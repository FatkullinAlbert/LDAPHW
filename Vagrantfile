Vagrant.configure("2") do |config|
  config.vm.box = "centos/stream8"
  config.vm.box_version = "20210210.0"

  config.vm.provider :virtualbox do |v|
    v.memory = 2048
    v.cpus = 1
  end

  boxes = [
    { :name => "ipa.otus.lan", :ip => "192.168.57.10", :memory => 3072 },
    { :name => "client1.otus.lan", :ip => "192.168.57.11", :memory => 2048 },
    { :name => "client2.otus.lan", :ip => "192.168.57.12", :memory => 2048 }
  ]

  boxes.each do |opts|
    config.vm.define opts[:name] do |config|
      config.vm.hostname = opts[:name]
      config.vm.network "private_network", ip: opts[:ip]
      config.vm.provider :virtualbox do |vb|
        vb.memory = opts[:memory]
        vb.cpus = 1
      end
    end
  end
end
