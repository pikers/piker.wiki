If you're a (shudder) windows user here are some instructions and guides on how to set up a linux system on your "PC" to begin aiding in providing data infrastructure to the `piker` community. One interesting setup to consider (before doing any of the below) is [enabling the Linux subsystem on Windows](https://www.windowscentral.com/how-install-linux-distros-windows-10) though likely it will be much easier to get going using a virtual machine.
 
#### VMs
- list of [supported Linux distributions](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/Supported-Linux-and-FreeBSD-virtual-machines-for-Hyper-V-on-Windows?redirectedfrom=MSDN)
- list of [supported Ubuntu VMs](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/supported-ubuntu-virtual-machines-on-hyper-v)
- long [how to](https://www.windowscentral.com/how-run-linux-distros-windows-10-using-hyper-v) on setting up a linux VM on win 10
- how to [configure dynamic memory](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831766(v=ws.11)) to avoid allocating too much RAM away from windows

#### Containers
- read up on [`docker` for windows](https://docs.docker.com/docker-for-windows/)
- the [Linux containers on Hyper-V](https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/linux-containers) guide
- extensive [blog post](https://tippexs.github.io/docker/tutorial/2017/05/19/docker-mlkit-windows-setup.html) on setting up docker, moby, and linuxkit (likely out of date)