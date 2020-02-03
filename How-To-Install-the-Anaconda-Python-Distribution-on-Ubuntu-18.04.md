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
