Welcome to the synergia2-provisioning wiki!

To install Synergia2 using the script provided by this repository, it is sufficient to download the script:

```bash
wget https://raw.githubusercontent.com/fnalacceleratormodeling/synergia2-provisioning/master/clone-build-install.sh
chmod u+x clone-build-install.sh
```

Please read the top of the script, to help you determine what if anything might need adjusting for your platform.
In particular, on Fedora systems, one needs to un-comment the loading of the MPI module.
