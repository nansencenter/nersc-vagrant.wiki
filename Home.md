**NB! You have to destroy all your machines before git clone:**

If virtual machines already exist, "vagrant global-status" provides the listing.
Usually "vagrant destroy 2cf32b8" will suffice, but otherwise note that on every
platform, removing (or simply renaming) the ~/.vagrant.d directory deletes the
user data and running Vagrant will automatically regenerate a clean version, so
it is safe to remove user data at any time (assuming no existing VMs should be
kept; cf. https://docs.vagrantup.com/v2/installation/uninstallation.html)