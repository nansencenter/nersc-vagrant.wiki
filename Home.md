**NB! You have to destroy all your machines before git clone:**

If virtual machines already exist, "vagrant global-status" provides the listing.
Usually "vagrant destroy 2cf32b8" will suffice, but otherwise note that on every
platform, remove the ~/.vagrant.d directory to delete the user data.  Running
Vagrant will automatically regenerate any data necessary to run, so it is safe
to remove the user data at any time.
(from https://docs.vagrantup.com/v2/installation/uninstallation.html)