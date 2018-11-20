# Introduction

Vagrant is a tool for building and managing virtual machine environments in a single workflow.

- Home : https://www.vagrantup.com
- Documentation : https://www.vagrantup.com/docs/index.html
- Download : https://www.vagrantup.com/downloads.html

# Installation

```
brew cask install virtualbox virtualbox-extension-pack
brew cask install vagrant
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-disksize
```

[vagrant-vbguest plugin](https://github.com/dotless-de/vagrant-vbguest) 은 virtualbox 를 provider 로 사용할 떄 synced_folder 를 설정하면 아래와 같은 에러를 발생시키기 때문에 필요하다.

```
mount: unknown filesystem type ‘vboxsf’
```

[vagrant-disksize plugin](https://github.com/sprotheroe/vagrant-disksize) 은 disk size 를 변경하기 위해 필요하다. vagrant 자체에서는 disk size 를 위한 설정이 없는데 이 플러그인을 통해 disk size 를 변경할 수 있다. 아래와 같이 `Vagrantfile` 에 추가하면 된다.

```ruby
Vagrant.configure('2') do |config|
  config.vm.box = 'ubuntu/xenial64'
  config.disksize.size = '50GB'
end
```

# Deploy VM

Vagrant 가 VM 을 배포하기 위해서는 Box 와 `Vagrantfile` 이 필요하다.

## Vagrant Box

Vagrant 는 Box 라는 것을 기반으로 VM 을 생성한다. Box 는 Vagrant 에서 VM 구성을 위해 사용되는 Template 이라고 생각하면 된다. Box 와 `Vagrantfile` 을 조합하여 VM 을 구성한다.

> Boxes are the package format for Vagrant environments.

Box 는 [Vagrant Cloud](https://app.vagrantup.com/boxes/search)에서 검색해볼 수 있고, 아래 명령으로 download 받을 수도 있다.

```
$ vagrant box add centos/7
```

그리고 아래 명령으로 box 목록을 확인할 수 있다. 다운로드한 Box 는 default 로 `~/.vagrant.d/boxes` 에 저장된다.

```
$ vagrant box list
centos/7 (virtualbox, 1809.01)
```

## Vagrantfile

Vagrant 는 `Vagrantfile` 이라는 파일을 이용하여 어떻게 VM 을 구성할 지 정의한다. `Vagrantfile` 은 Ruby 언어를 기반으로 Vagrant 에서 정의한 DSL 을 사용하여 작성한다.

> The primary function of the Vagrantfile is to describe the type of machine required for a project, and how to configure and provision these machines.

`vagrant init` 명령을 실행하면 `Vagrantfile` 파일이 생성된다.

```
$ vagrant init
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
$ ls
Vagrantfile
```

Vagrant file example :

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

ENV["LC_ALL"] = "en_US.UTF-8"

Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"
  config.vm.provision "shell", inline: <<-SHELL
    ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime;
    echo -e "passwd\npasswd" | passwd;
    sed  -i 's/#PermitRootLogin yes/PermitRootLogin yes/g' /etc/ssh/sshd_config;
    sed  -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config;
    sudo systemctl restart sshd;
  SHELL

  config.vm.define "namenode" do |node|
    node.vm.hostname = "namenode"
    node.vm.network "private_network", ip: "192.168.50.10"
    node.vm.synced_folder "/Users/youngho/vagrant/synced_folder", "/synced_folder", automount: true
    node.disksize.size = "40GB"
    node.vm.provider "virtualbox" do |vb|
      vb.memory = 4096
      vb.cpus = 2
    end
  end

  config.vm.define "datanode1" do |node|
    node.vm.hostname = "datanode1"
    node.vm.network "private_network", ip: "192.168.50.11"
    node.disksize.size = "50GB"
    node.vm.provider "virtualbox" do |vb|
      vb.memory = 8192
      vb.cpus = 2
    end
  end

  config.vm.define "datanode2" do |node|
    node.vm.hostname = "datanode2"
    node.vm.network "private_network", ip: "192.168.50.12"
    node.disksize.size = "50GB"
    node.vm.provider "virtualbox" do |vb|
      vb.memory = 8192
      vb.cpus = 2
    end
  end
end
```

VM 이 생성되면 기본적으로 `root` 와 `vagrant` 라는 계정이 존재한다. 위의 `Vagrant` 파일에서 provision 을 정의하여 `passwd` 명령을 실행하는데, 이때 비밀번호가 설정되는 계정은 `root` 이다.

VM 에 `vagrant ssh` 명령으로 접속하면 기본적으로 `vagrant` 계정으로 접속된다. `root` 계정으로 SSH 접속하려면 위의 `Vagrantfile` 에서 정의한 IP 를 사용하여 접속해야 한다. 즉, `ssh root@192.168.50.10` 과 같이 ssh client 를 실행하여 접속할 수 있다.

자주 사용되는 설정 :

- `config.vm.boot_timeout`
- `config.vm.box`
- `config.vm.box_check_update`
- `config.vm.box_url`
- `config.vm.box_version`
- `config.vm.hostname`
- `config.vm.network`
- `config.vm.provider`
- `config.vm.provision`
- `config.vm.synced_folder`

## Useful commands

- `vagrant box add`
- `vagrant box list`
- `vagrant init`
- `vagrant up`
- `vagrant resume`
- `vagrant halt`
- `vagrant suspend`
- `vagrant destroy`

자세한 내용은 [공식 문서](https://www.vagrantup.com/docs/index.html)를 참고하자.