# Qwen3.8-27B-on-16GB
How to run Qwen3.8-27B on a GPU with 16GB vRAM and access them over OpenWEB UI or opencode agent.<br>
In this repository you will find the resources, which are needed to run llama.cpp in a docker container<br>
and host e.g. Qwen3.8-27 and expose it as OpenAI-API endpoint.<br>
In this repository is our focus to run the container on NVIDIA GPU´s.<br>
But you can also change the setup, so that it can run on AMD GPU´s, INTEL GPU´s or ...<br>

## Install NVIDIA Container toolkit
Follow this instructions [NVIDIA-Toolkit-Docu](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)<br>
For the AMD Container documentation see here
[AMD-ROCm-Docu](https://rocm.docs.amd.com/projects/install-on-linux/en/develop/how-to/docker.html)<br>
[AMD-Container-Toolkit](https://instinct.docs.amd.com/projects/container-toolkit/en/latest/container-runtime/quick-start-guide.html)<br>

### Check NVIDIA-Installation
For the complete docu see here [NVIDIA Run Sample Workload](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/sample-workload.html)
```
sudo docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi
```
You should see something like this
```
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 535.86.10    Driver Version: 535.86.10    CUDA Version: 12.2     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  Tesla T4            On   | 00000000:00:1E.0 Off |                    0 |
| N/A   34C    P8     9W /  70W |      0MiB / 15109MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```

## Run this Docker-Environment
