This tutorial will guide you through installing the Python 3 version of Anaconda on an Ubuntu 18.04 server. 

### Prerequisites

Before you begin with this guide, you should have a non-root user with sudo privileges set up on your server. 

### Installing Anaconda

The best way to install Anaconda is to download the latest Anaconda installer bash script, verify it, and then run it.

Find the latest version of Anaconda for Python 3 at the [ Anaconda Downloads page](https://www.anaconda.com/distribution/). At the time of writing, the latest version is 2019.03, but you should use a later stable version if it is available.

Next, change to the _/tmp_ directory on your server. This is a good directory to download ephemeral items, like the Anaconda bash script, which we won’t need after running it.

    $ cd /tmp

Use _curl_ to download the link that you copied from the Anaconda website:

    $ curl -O https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh

We can now verify the data integrity of the installer with cryptographic hash verification through the SHA-256 checksum. We’ll use the _sha256sum_ command along with the filename of the script:

    $ sha256sum Anaconda3-2019.03-Linux-x86_64.sh

You’ll receive output that looks similar to this:

    Output
    45c851b7497cc14d5ca060064394569f724b67d9b5f98a926ed49b834a6bb73a  Anaconda3-2019.03-Linux-x86_64.sh

You should check the output against the hashes available at the Anaconda with Python 3 on 64-bit Linux page for your appropriate Anaconda version. As long as your output matches the hash displayed in the _sha2561_ row, you’re good to go.

Now we can run the script:

    $ bash Anaconda3-2019.03-Linux-x86_64.sh

You’ll receive the following output:

    Output

    Welcome to Anaconda3 2019.03

    In order to continue the installation process, please review the license
    agreement.
    Please, press ENTER to continue
    >>> 

Press _ENTER_ to continue and then press _ENTER_ to read through the license. Once you’re done reading the license, you’ll be prompted to approve the license terms:

    Output
    Do you approve the license terms? [yes|no]

As long as you agree, type _yes_.

At this point, you’ll be prompted to choose the location of the installation. You can press _ENTER_ to accept the default location, or specify a different location to modify it.

    Output
    Anaconda3 will now be installed into this location:
    /home/yuan/anaconda3

      - Press ENTER to confirm the location
      - Press CTRL-C to abort the installation
      - Or specify a different location below

    [/home/yuan/anaconda3] >>> 

The installation process will continue. Note that it may take some time. 

Once installation is complete, you’ll receive the following output:

    Output
    ...
    installation finished.
    Do you wish the installer to prepend the Anaconda3 install location
    to PATH in your /home/yuan/.bashrc ? [yes|no]
    [no] >>> 

Type _yes_ so that you can use the _conda_ command. You’ll receive the following output next:

    Output
    Appending source /home/yuan/anaconda3/bin/activate to /home/yuan/.bashrc
    A backup will be made to: /home/yuan/.bashrc-anaconda3.bak
    ...

You can now activate the installation by sourcing the _~/.bashrc_ file:

    $ source ~/.bashrc

Once you have done that, you can verify your install by making use of the _conda_ command, for example with list:

    $ conda list

You’ll receive output of all the packages you have available through the Anaconda installation:

    Output
    # packages in environment at /home/sammy/anaconda3:
    #
    # Name                    Version                   Build  Channel
    _ipyw_jlab_nb_ext_conf    0.1.0                    py37_0  
    alabaster                 0.7.12                   py37_0  
    anaconda                  2019.03                  py37_0  
    ...

Now that Anaconda is installed, we can go on to setting up Anaconda environments.
  
### Setting Up Anaconda Environments

Anaconda virtual environments allow you to keep projects organized by Python versions and packages needed. For each Anaconda environment you set up, you can specify which version of Python to use and can keep all of your related programming files together within that directory.

First, we can check to see which versions of Python are available for us to use:

    $ conda search "^python$"

You’ll receive output with the different versions of Python that you can target, including both Python 3 and Python 2 versions. Since we are using the Anaconda with Python 3 in this tutorial, you will have access only to the Python 3 versions of packages.

Let’s create an environment using the most recent version of Python 3. We can achieve this by assigning version 3 to the _python_ argument. We’ll call the environment _my_env_, but you’ll likely want to use a more descriptive name for your environment especially if you are using environments to access more than one version of Python.

    $ conda create --name my_env python=3

We’ll receive output with information about what is downloaded and which packages will be installed, and then be prompted to proceed with _y_ or _n_. As long as you agree, type _y_.

The _conda_ utility will now fetch the packages for the environment and let you know when it’s complete.

You can activate your new environment by typing the following:

    $ conda activate my_env

With your environment activated, your command prompt prefix will change:

    (my_env) yuan@ewok07:~$

Within the environment, you can verify that you’re using the version of Python that you had intended to use:
  
    (my_env) yuan@ewok07:~$  python --version
    Python 3.8.1

When you’re ready to deactivate your Anaconda environment, you can do so by typing:

    (my_env) yuan@ewok07:~$ conda deactivate

Note that you can replace the word _source_ with . to achieve the same results.

To target a more specific version of Python, you can pass a specific version to the _python_ argument, like 3.5, for example:

    $ conda create -n my_env35 python=3.5

You can update your version of Python along the same branch (as in updating Python 3.5.1 to Python 3.5.2) within a respective environment with the following command:

     (my_env) yuan@ewok07:~$ conda update python

If you would like to target a more specific version of Python, you can pass that to the python argument, as in _python=3.3.2_

You can inspect all of the environments you have set up with this command:

    $ conda info --envs
    # conda environments:
    #
    base                     /home/yuan/anaconda3
    my_env                *  /home/yuan/anaconda3/envs/my_env
    my_env35                 /home/yuan/anaconda3/envs/my_env35

The asterisk indicates the current active environment.

Each environment you create with conda create will come with several default packages:

* openssl
* pip
* python
* readline
* setuptools
* sqlite
* tk
* wheel
* xz
* zlib

You can add additional packages, such as _numpy_ for example, with the following command:

    $ conda install --name my_env numpy

If you know you would like a _numpy_ environment upon creation, you can target it in your _conda_ create command:

    $ conda create --name my_env python=3 numpy

If you are no longer working on a specific project and have no further need for the associated environment, you can remove it. To do so, type the following:

    $ conda remove --name my_env35 --all

Now, when you type the _conda info --envs_ command, the environment that you removed will no longer be listed. 

### Updating Anaconda

You should regularly ensure that Anaconda is up-to-date so that you are working with all the latest package releases.

To do this, you should first update the _conda_ utility:

    $ conda update conda (this is not for my case)
    (my_env) yuan@ewok07:~$ conda update -n base -c defaults conda

When prompted to do so, type _y_ to proceed with the update.

Once the update of _conda_ is complete, you can update the Anaconda distribution:

     (my_env) yuan@ewok07:~$ conda update -n base -c defaults anaconda

Again when prompted to do so, type _y_ to proceed.

This will ensure that you are using the latest releases of _conda_ and Anaconda.


### Uninstalling Anaconda

If you are no longer using Anaconda and find that you need to uninstall it, you should start with the _anaconda-clean_ module, which will remove configuration files for when you uninstall Anaconda.

     $ conda install anaconda-clean

Type _y_ when prompted to do so.

Once it is installed, you can run the following command. You will be prompted to answer y before deleting each one. If you would prefer not to be prompted, add _--yes_ to the end of your command:

     $ anaconda-clean

This will also create a backup folder called _.anaconda_backup_ in your home directory:

    Output
    $ Backup directory: /home/sammy/.anaconda_backup/2018-05-23T213826

You can now remove your entire Anaconda directory by entering the following command:

    $ rm -rf ~/anaconda3

Finally, you can remove the PATH line from your _.bashrc_ file that Anaconda added. To do so, first open a text editor such as nano:

    $ nano ~/.bashrc

Then scroll down to the end of the file (if this is a recent install) or type _CTRL + W_ to search for Anaconda. Delete or comment out the _export PATH_ line:
            /home/yuan/.bashrc

    ...
    # added by Anaconda3 installer
    export PATH="/home/yuan/anaconda3/bin:$PATH"

When you’re done editing the file, type _CTRL + X_ to exit and y to save changes.

Anaconda is now removed from your server.
