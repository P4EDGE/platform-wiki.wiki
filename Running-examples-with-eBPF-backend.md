# Installing the eBPF backend

To run eBPF download P4C from GitHub.
```
git clone --recursive https://github.com/p4lang/p4c.git
```
Build P4C
```
mkdir build
cd build
cmake .. <optional arguments>
make -j4
make -j4 check

sudo make install
```

# Running examples with eBPF
## Compile the switch program
Enter the P4C directory and compile the switch program from the P4 code
```
make -f backends/ebpf/runtime/kernel.mk BPFOBJ=out.o P4FILE=~/examples/psa/basic_mirror.p4 P4C=p4c-ebpf psa --trace
```
## Load the pipeline
Use the psabpf-ctl command to load the binary to a pipeline
```
psabpf-ctl pipeline load id PIPELINE_ID BINARY e.g.:
psabpf-ctl pipeline load id 1234 out.o
```

## Assign ports to the pipeline
```
psabpf-ctl add-port pipe 1234 dev enp3s0
psabpf-ctl add-port pipe 1234 dev enp4s0
```

# Troubleshooting
If no traffic goes through, setting the interfaces into promiscuous mode may be required.
```
ifconfig enp3s0 promisc
ifconfig enp4s0 promisc
```