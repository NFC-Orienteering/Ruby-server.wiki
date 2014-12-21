I have looked at [Vagrant](https://www.vagrantup.com/) to help with the irritating task of installing Ruby to Windows.

# Steps

1. Clone `orienteering_app` repository to your computer.  **Vagrantfile** is available in Git repo, it's used to configure the virtual machine. 

2. Install [Vagrant](https://www.vagrantup.com/). 

3. Make sure SSH client is available in your PATH. Easiest way is to include Git binary folder to the PATH, mine was `C:\Program Files (x86)\Git\bin`. You can test if it's working with `ssh -v` , it should print version details...

4. Install **[librarian-chef vagrant plugin](https://github.com/emyl/vagrant-librarian-chef-nochef)**. Command: `vagrant plugin install vagrant-librarian-chef-nochef`

5. `vagrant up` and (hopefully) you're running the Rails web server!

-> **NOTE** when I tried this from clean, I got some error "_undefined method rbenv_rehash_". There is issue open [here](https://github.com/fnichol/chef-rbenv/issues/98). It's somehome related to installing Ruby bundler or something... **BUT** no worries, after the error just type

 `vagrant reload --provision` and it should work...

6. localhost:3000 to your browser :) You can edit the files normally in Windows, they are automatically synced to virtual machine by Vagrant.

7. You can connect to the virtual machine itself with `vagrant ssh`

# About Chef & Librarian

[Librarian-chef](https://github.com/applicationsonline/librarian-chef) is used to do Chef provisioning in Vagrant. 

[Chef](https://www.chef.io/chef/) is a configuration management tool, with which you can do "infrastructure as code". You can define 'cookbooks' to automate installation of servers and needed software.

Librarian is a kind of package manager for Chef cookbooks. A **Cheffile** is used to define what cookbooks are used. Librarian will download them to /cookbooks -folder. In **Vagrantfile** we use [Chef solo](https://docs.vagrantup.com/v2/provisioning/chef_solo.html) to deploy cookbooks inside our Vagrant VirtualMachine. For example PostgreSQL server is installed easily with Chef.

`config.vm.provision "chef_solo" do |chef|
    chef.cookbooks_path = ["cookbooks", "site-cookbooks"]

    chef.add_recipe "apt"
    chef.add_recipe "openssl"
    chef.add_recipe "postgresql"
    chef.add_recipe "ruby_build"
    chef.add_recipe "rbenv::user"
    chef.add_recipe "rbenv::vagrant"
    chef.add_recipe "postgresql::server"
    chef.add_recipe "postgresql::client"
.
.
.`

We can use Chef for controlled deployment of the application to production server(s).
