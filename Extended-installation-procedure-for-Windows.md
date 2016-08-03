### Basic installation procedure
1. Install VirtualBox
1. Install Vagrant
1. Install MobaXTerm
1. Download or clone nersc-vagrant
1. Launch MobaXTerm 'cmd' or 'powershell' terminal inside nersc-vagrant
1. Run `vagrant up course`
1. Create new SSH session in MobaXTerm. Host: 127.0.0.1, username: vagrant, port: 2222

### Mount folders with data
1. Edit your Vagrantfile and add `config.vm.synced_folder "C:\\windows_folder\\", "/home/vagrant/linux_dir"`
1. Optionally increase `v.memory = 10000` and `v.cpus = 6` inside `config.vm.provider "virtualbox" do |v|`
1. Restart VM by `vagrant halt course` and `vagrant up course`
1. Optionally add main.yml to provisioning/roles/localvm/defaults with the following content:
```
mount_network_folders: 
uid: 
gid: 
mount_name: 
mount_src: 
mounted_dirs: 
username: 
password: 
domain: 
```
1. Provision VM by `vagrant provision course`

### Install additional Python packages
1. Connect to VM using MobaXTerm
1. Install packages preferably from conda-forge channel: `conda install -c conda-forge mahotas scikit-learn`

### Install Python packages for development
1. Choose folder to contain packages under development (e.g. /vagrant/shared/course_vm)
1. Add to .bashrc: `export PYTHONPATH=/vagrant/shared/course_vm`
1. Download or clone your packages (which should have __init__ in the root folder to this folder): `git clone https://github.com/nansencenter/sentinel1denoised.git`

### Download watermask
1. Download ftp://ftp.nersc.no/pub/nansat/MOD44W.tgz and uncompress into /vagrant/shared/MOD44W/
1. Add to .bashrc export MOD44WPATH=/vagrant/shared/MOD44W/