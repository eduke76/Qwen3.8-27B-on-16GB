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
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 5060 Ti     Off |   0000FDB2:00:00.0 Off |                  N/A |
|  0%   31C    P8              6W /  180W |       0MiB /  16311MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    No running processes found                                                           |
+-----------------------------------------------------------------------------------------+
```

## Run this Docker-Environment

### Create the Docker-Network(s):
```
docker network create frontend
```

### Create the folder structure:
```
mkdir -p /Containers
cd /Containers
git clone https://github.com/eduke76/Qwen3.8-27B-on-16GB.git

mkdir -p /Containers/llama-cpp/hf-cache
mkdir /Containers/llama-cpp/models
mkdir /Containers/llama-cpp/open-webui

mkdir /Containers/traefik/certs
```

### Start the Containers with docker compose:
To use the traefik proxy for HTTPs connections, first create a certificate and key file in the folder: /Containers/traefik/certs<br>
```
cd /Containers/traefik
docker compose up -d

cd ../llm
docker compose up -d
```

### Check the llm Container
Execute nvidia-smi from your local host or from inside of the llm container:
```
docker exec -it llama-cpp-llm-1 nvidia-smi
```
You should see, that llama-server is running and the Qwen3.8-27b Model consumes 13.5GB vRAM after the startup.
```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 5060 Ti     Off |   0000FDB2:00:00.0 Off |                  N/A |
|  0%   31C    P8              6W /  180W |   14454MiB /  16311MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A          660428      C   /app/llama-server                     14444MiB |
+-----------------------------------------------------------------------------------------+
```

## Use the LLM with OpenCode Agent
### OpenCode Agent Install
For the latest Installation documentation see [Opencode Docs](https://opencode.ai/product)<br>
Or run the OpenCode Agent inside a container.
### Configure OpenCode
Edit the files unter opencode for your needs and environment and copy the files to your users home directory.<br>
e.g. for Linux:
```
mkdir -p ~/.config/opencode/
cp -r /Containers/opencode/ ~/.config/opencode/
```
### Start OpenCode Agent
```
opencode
```
## Configuration Details
### Huggingface
Use a GGUF-based model like this one: [Qwen3.8-27b-GGUF](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)

## Other references
- [llamacpp-serve](https://github.com/SpotDraft/llamacpp-serve/tree/master)
