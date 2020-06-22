# DeepGreen interactive debugging (if you don't own a GPU).
## SSH things

DeepGreen's GPU nodes are not visible from the public internet. To login to them we need to have one reserved through SLURM, and then logged into it through one of the login nodes of either Bluemoon or DeepGreen. This is known as ssh hopping. We can do this manually (e.g. ssh into login node then ssh into gpu node) but VS Code requires automatic hopping to be setup.

To enable this, we need to setup two things:
1. SSH keys to enable password-less login.
2. An SSH config file to enable us to type ```ssh <username>@dg-gpunode<id>``` to login to a GPU node. This file will inform our computer what path it should take to reach the gpu node.

### SSH Keys

If you already know what ssh keys are, skip this section.

The simple way to ssh into a computer is to type ```ssh <username>@<url>``` followed by entering in a password into a terminal. If you are using long complex and unique passwords (as you should!) it may become annoying to have to type your password each time you want to ssh into a computer.

Instead of typing our password each time, we can generate public private key pair and securely authenticate ourselves to the remote computer. 
* Follow the GitHub [documentation](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) for such a public private key pair. You can also use this public private key pair for GitHub authentication.

Copy your public key (probably at ```~/.ssh/id_rsa.pub```) to a line in the ```~/.ssh/authorized_keys``` file on your remote server. If this file does not create, create it.

### SSH configuration file
Instead of typing ```ssh <username>@<url>``` to login to our remote server, we can setup ssh to simply type ```ssh <short name>``` to login to our remote server.

To do this we create a text file called ```config``` in the ```~/.ssh``` directory of your home directory and add the following lines:

```
Host bluemoon-user2
  HostName bluemoon-user2.uvm.edu
  User <username>
```

Next, to setup the same thing for DeepGreen's GPU nodes, we need to add the following text to the bottom of our ```config``` file. This will route the SSH connection through the Bluemoon login node.

```
Host dg-gpunode02
  User <username>
  ProxyCommand ssh bluemoon-user1 nc dg-gpunode02 22
```


## VS Code remote debugging with SLURM
VS Code supports remote debugging. Documentation [here](https://code.visualstudio.com/docs/remote).

### Install required software
* Download [VS Code](https://code.visualstudio.com)
* Install the [Remote Development extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)

## Starting a session:
* Login into DeepGreen's login node and start a job (probably interactive)
    * e.g. ```srun -N 1 -p dg-jup --ntasks=4 --gres=gpu:1 --pty bash```
    * Now, in another terminal, you can ssh directly into the gpu compute node.
* Open VS Code and connect to the gpu compute node that you were allocated as described in the Remote Development extension documentation (see above)



