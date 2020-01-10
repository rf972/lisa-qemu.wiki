We are currently working on integration between LISA tool and QEMU.
Our goal is to allow developers to test the impact of modifications on
aarch64 architectures with complex NUMA topologies.
Currently we are focusing on testing kernel CFS scheduler task placement
decision mechanism interaction with NUMA_BALANCING<BR>

In order to simplify (speed up) development process we created scripts
and configuration files which allow developers to quickly create QEMU VM's
with configurable number of cores and NUMA nodes.
We also created script to install custom build kernel on these VM's.
Once VM is configured with desired topology and kernel version developers
can run interactive and/or automated LISA tests.<BR>

Please note, that you do not need physical aarch64 hardware.<BR>
Reasonably powerful Intel machine is enough. (We using PowerEdge-R720)<BR>
We are using QEMU as emulator (TCG).<BR>
Support for KVM is on our TODO list.<BR>

Our approach is to contribute improvements in QEMU and LISA back to
the mainstream. In our repository we will keep scripts and configurations
belonging to the integration between LISA and QEMU.<BR>

We would like to ask your opinion about this project.<BR>
Do you think it may be useful ?<BR>
Are there other functionality you may be interested in ?<BR>
Feel free to contact us:<BR>
robert.foley@linaro.org<BR>

References:<BR>
Our project: https://github.com/rf972/lisa-qemu<BR>
QEMU: https://www.qemu.org/<BR>
LISA: https://github.com/ARM-software/lisa<BR>

LISA Overview:<BR>
The LISA project provides a toolkit that supports regression testing
and interactive analysis of Linux kernel behavior.
LISA’s goal is to help Linux kernel developers measure the impact of
modifications in core parts of the kernel.
LISA itself runs on a host machine, and uses the devlib toolkit to
interact with the target via SSH, ADB or telnet.
LISA provides features to describe workloads (notably using rt-app)
and run them on targets.
It can collect trace files from the target OS (e.g. systrace and
ftrace traces), parse them via the TRAPpy framework.
These traces can then be parsed and analysed in order to examine
detailed target behaviour during the workload’s execution.
