# Docker images for Yawcam Ai
Yawcam Ai is available on [Docker Hub](https://hub.docker.com/u/yawcam) for easy deployment.  
The following images are provided:

| Image                   | Description                                                                                                                   |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `yawcam/yawcam-ai`      | Detection with CPU or Intel OpenVINO (GPU & NPU on `amd64`).                                                                  |
| `yawcam/yawcam-ai-cuda` | Detection with Nvidia GPU (CUDA) and/or Intel OpenVINO (GPU & NPU on `amd64`).<br/>(Graceful fallback to CPU if unavailable) |
| `yawcam/yawcam-ai-full` | All models, CUDA libs, and Intel OpenVINO libs (`amd64`) included.<br/>No downloads required during initial setup.            |

<br/>

# Architecture
All images support multiple architectures, including `linux/amd64` and `linux/arm64`.
This allows you to run the images on a variety of platforms, such as x86_64 based PCs, servers, NAS devices or NUCs
and ARM-based devices like Raspberry Pi.

Note that Intel OpenVINO (GPU & NPU) hardware acceleration is only available on `linux/amd64`.

If you are running Docker on a Windows host, please make sure to run Docker inside WSL2.
See the [Windows considerations](#windows-considerations) section below for more info.

<br/>

# Tags
The images are tagged with version number and `latest` or `edge` tags:

| Tag            | Description                          |
|----------------|--------------------------------------|
| `latest`       | Latest stable release                |
| `edge`         | Most recent release (Stable OR Beta) |
| `1.7.0`        | Specific version (example)           |
| `1.8.0-beta.3` | Specific version (example)           |

Please note that the `edge` tag will always point to the most recent version, regardless if that version is stable or beta.
So choose the `edge` tag if you always want the newest features and improvements as soon as they are available.

Choose the `latest` tag if you prefer a more stable experience. The example docker compose files use the
`latest` tag by default.

<br/>

# Running `yawcam-ai` with Docker Compose
Use this image to run Yawcam Ai with detection on CPU or with an Intel GPU / Intel AI Boost NPU using OpenVINO (`amd64` only).
View/modify the example compose file [yawcam-ai/compose.yaml](./yawcam-ai/compose.yaml) before running (uncomment the
`devices:` entries if you want to pass through an Intel GPU and/or NPU):
```bash
docker pull yawcam/yawcam-ai:latest
docker compose -f ./yawcam-ai/compose.yaml up -d
```
Open the Yawcam Ai web interface in your browser at `http://localhost:5995` (or replace `localhost` with the IP address 
or hostname of your Docker host).

<br/>

# Running `yawcam-ai-cuda` with Docker Compose
Use this image to run Yawcam Ai with detection using an Nvidia GPU with CUDA support — and optionally also an Intel GPU
or NPU via OpenVINO on hybrid `amd64` hosts. Nvidia GPU acceleration requires the
[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
and a host Nvidia driver (version **580** or later on Linux). View/modify the example compose file
[yawcam-ai-cuda/compose.yaml](./yawcam-ai-cuda/compose.yaml) before running:
```bash
docker pull yawcam/yawcam-ai-cuda:latest
docker compose -f ./yawcam-ai-cuda/compose.yaml up -d
```
Open the Yawcam Ai web interface in your browser at `http://localhost:5995` (or replace `localhost` with the IP address 
or hostname of your Docker host).

<br/>

# Running `yawcam-ai-full` with Docker Compose
Use this image to run Yawcam Ai with all models, CUDA libraries, and Intel OpenVINO libraries (`amd64`) included. This
image does not require any downloads during the initial setup. View/modify the example compose file
[yawcam-ai-full/compose.yaml](./yawcam-ai-full/compose.yaml) before running (on hosts without an Nvidia GPU or Nvidia
Container Toolkit, remove or comment out `runtime: nvidia` and `NVIDIA_VISIBLE_DEVICES`):
```bash
docker pull yawcam/yawcam-ai-full:latest
docker compose -f ./yawcam-ai-full/compose.yaml up -d
```
Open the Yawcam Ai web interface in your browser at `http://localhost:5995` (or replace `localhost` with the IP address 
or hostname of your Docker host).

<br/>

# Intel GPU & NPU passthrough (OpenVINO & VA-API/QSV)
All `linux/amd64` images include Intel GPU OpenCL, VA-API/QSV, and Intel AI Boost NPU user-space drivers out of the box.
To expose your Intel hardware to the container, uncomment the matching device lines in `compose.yaml` (or pass `--device`
to `docker run`):

```yaml
    devices:
      - /dev/dri:/dev/dri       # Intel GPU (OpenVINO GPU & FFmpeg VA-API/QSV)
      # - /dev/accel:/dev/accel # Intel AI Boost NPU (uncomment ONLY if your host has an Intel NPU)
```

- **Intel GPU (`/dev/dri`):** Supports Gen9–Gen12 Intel GPUs (6th–14th Gen Intel Core, N100/N150, Arc Alchemist, and
  Core Ultra Series 1 / Meteor Lake) out of the box. For FFmpeg hardware video decoding on Linux, `vaapi` works across
  all supported generations, while `qsv` is supported on 6th–12th Gen Intel GPUs (use `vaapi` on Core Ultra / Meteor Lake
  and newer).
- **Intel NPU (`/dev/accel`):** Only map `/dev/accel` if `/dev/accel` exists on the host (Docker fails to start if a
  mapped device does not exist). The host Linux kernel must have the `intel_vpu` driver and NPU firmware installed.
  Core Ultra Series 1 & 2 NPUs (Meteor Lake, Lunar Lake, Arrow Lake) work out of the box.
- **Hybrid Nvidia + Intel hosts:** Use `yawcam/yawcam-ai-cuda` with both `runtime: nvidia` and `devices: [/dev/dri:/dev/dri]`
  (and/or `/dev/accel:/dev/accel`) to run CUDA and OpenVINO models simultaneously without pulling `yawcam-ai-full`.
- **Newer Intel Xe2 GPUs (Lunar Lake, Arrow Lake, Arc Battlemage):** The default images keep Ubuntu 24.04's OpenCL
  driver to preserve Gen9–Gen11 support. If you need Xe2 GPU acceleration, see [BUILD.md](./BUILD.md#building-for-newer-intel-xe2-gpus)
  or use a Docker Compose inline overlay to upgrade `intel-opencl-icd` from `https://repositories.intel.com/gpu/ubuntu`.

<br/>

# Windows considerations
When running the Yawcam Ai Docker containers on a Windows host, Yawcam Ai will not work as expected when mounting volumes
from the Windows file system. This is due to limitations in how Docker interacts with the Windows file system when running 
Linux containers.

Therefore, it is recommended to run Docker inside WSL2 on Windows hosts, and store the mounted volumes inside the WSL2 
file system. Running Yawcam Ai in this way works as expected.

<br/>

# Community contributed images
There are some community contributed Docker images available. These images are not officially maintained by the 
Yawcam Ai project, but they may offer additional features or platforms:

- [855princekumar/yawcam-ai-dockerized](https://github.com/855princekumar/yawcam-ai-dockerized) - A community maintained image for Yawcam Ai. (Supports experimental Alpine Linux base image)

<br/>

# Building your own images
If you want to build your own Docker images for Yawcam Ai, please refer to the [BUILD.md](./BUILD.md) file.   