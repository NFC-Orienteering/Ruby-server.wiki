I have looked at [Vagrant](https://www.vagrantup.com/) to help with the irritating task of installing Ruby to Windows.

Clone `orienteering_app` repository to your computer.

**Vagrantfile** is available in Git repo. You just need to install Vagrant from their homepage and make sure that ssh client is available in PATH (easiest way is to include Git binary folder to the PATH, mine was `C:\Program Files (x86)\Git\bin`)

Install **[librarian-chef](https://github.com/emyl/vagrant-librarian-chef-nochef)** to vagrant as plugin. Command: `vagrant plugin install vagrant-librarian-chef-nochef`


Then just `vagrant up` and (hopefully) you're running the Rails web server (NOTE THIS IS NOT READY YET, I WILL TRY TO CONFIGURE IT DURING CHRISTMAS HOLIDAYS).