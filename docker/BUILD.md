# Building Yawcam Ai container images
This repo contains Dockerfiles and related resources for building Yawcam Ai container images.

## Available Dockerfiles
All Dockerfiles handle multi-platform builds with buildx and can produce images for the architectures `linux/amd64` and `linux/arm64`.

- `yawcam-ai/`[Dockerfile](./yawcam-ai/Dockerfile): Builds a Yawcam Ai image for CPU and Intel OpenVINO (GPU & NPU on `amd64`).
- `yawcam-ai-cuda/`[Dockerfile](./yawcam-ai-cuda/Dockerfile): Builds a Yawcam Ai image with CUDA 13.3 support for NVIDIA GPUs plus Intel OpenVINO (GPU & NPU on `amd64`).
- `yawcam-ai-full/`[Dockerfile](./yawcam-ai-full/Dockerfile): Builds a Yawcam Ai image with all models, CUDA libs, and Intel OpenVINO libs (`amd64`) included. No downloads required during initial setup.

## Building locally with buildx
To build the images locally using Docker buildx, follow these steps:

1) Only needed once: Prepare a buildx builder that supports multi-platform builds and cross-architecture emulation. 
    You can do this by running the following commands in your terminal:
    ```bash
    # create and switch to a docker-container builder (uses proper emulation)
    docker buildx create --name mybuilder --driver docker-container --use
    
    # bootstrap builder (starts containers)
    docker buildx inspect --bootstrap
    
    # register QEMU binfmt handlers for cross-arch emulation (required once)
    docker run --privileged --rm tonistiigi/binfmt --install all
    
    # optionally verify binfmt entries
    docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
    ```

2) From the `docker/` directory, run the buildx build command to build and push the desired image (`yawcam-ai` or `yawcam-ai-cuda`):
    ```bash
    cd docker
    export TAG="latest"                 # set desired image tag
    export YAWCAM_VERSION="1.12.0"      # set desired Yawcam Ai version
    export DOCKER_USER="<docker-user>"  # set your Docker Hub username
    export TS_VERSION=$(tr -d '\r\n' < ./tailscale_version.txt)
    export NPU_DRIVER_RELEASE=$(tr -d '\r\n' < ./npu_driver_version.txt)
    docker buildx build \
      --build-arg YAWCAM_VERSION=${YAWCAM_VERSION} \
      --build-arg TS_VERSION=${TS_VERSION} \
      --build-arg NPU_DRIVER_RELEASE=${NPU_DRIVER_RELEASE} \
      --platform linux/amd64,linux/arm64 \
      --tag ${DOCKER_USER}/yawcam-ai:${TAG} \
      --tag ${DOCKER_USER}/yawcam-ai:${YAWCAM_VERSION} \
      -f ./yawcam-ai/Dockerfile ./yawcam-ai --push
    ```
   Alternatively, you can build for a single platform and store the image locally without pushing it to Docker Hub:
    ```bash
    docker buildx build \
      --build-arg YAWCAM_VERSION=${YAWCAM_VERSION} \
      --build-arg TS_VERSION=${TS_VERSION} \
      --build-arg NPU_DRIVER_RELEASE=${NPU_DRIVER_RELEASE} \
      --platform linux/amd64 \
      --tag yawcam-ai:${TAG} \
      --tag yawcam-ai:${YAWCAM_VERSION} \
      -f ./yawcam-ai/Dockerfile ./yawcam-ai --load
    ```
   To build `yawcam-ai-full` (which extends `${DOCKER_USER}/yawcam-ai-cuda:${YAWCAM_VERSION}`, so build/push or load `yawcam-ai-cuda` first):
    ```bash
    docker buildx build \
      --build-arg DOCKER_USER=${DOCKER_USER} \
      --build-arg YAWCAM_VERSION=${YAWCAM_VERSION} \
      --platform linux/amd64,linux/arm64 \
      --tag ${DOCKER_USER}/yawcam-ai-full:${TAG} \
      --tag ${DOCKER_USER}/yawcam-ai-full:${YAWCAM_VERSION} \
      -f ./yawcam-ai-full/Dockerfile ./yawcam-ai-full --push
    ```

## Building for newer Intel Xe2 GPUs
By default (`INTEL_GPU_DRIVER="default"`), `yawcam-ai` and `yawcam-ai-cuda` use Ubuntu 24.04's `intel-opencl-icd`
package for broad Gen9–Gen12 Intel GPU compatibility (6th–14th Gen Intel Core, N100/N150, Arc Alchemist, Meteor Lake).

To build an `amd64` image with Intel's modern compute runtime (`https://repositories.intel.com/gpu/ubuntu`) for Xe2
GPUs (Lunar Lake, Arrow Lake, Arc Battlemage B-series — note this drops Gen9–Gen11 GPU support), pass
`--build-arg INTEL_GPU_DRIVER=modern`:
```bash
docker buildx build \
  --build-arg YAWCAM_VERSION=${YAWCAM_VERSION} \
  --build-arg TS_VERSION=${TS_VERSION} \
  --build-arg NPU_DRIVER_RELEASE=${NPU_DRIVER_RELEASE} \
  --build-arg INTEL_GPU_DRIVER=modern \
  --platform linux/amd64 \
  --tag yawcam-ai:${TAG}-xe2 \
  -f ./yawcam-ai/Dockerfile ./yawcam-ai --load
```

## Updating `npu_driver_version.txt`
Intel Linux NPU user-space driver releases are published at
https://github.com/intel/linux-npu-driver/releases.

Look for the `-ubuntu2404.tar.gz` asset under the desired release tag and store `<tag>/<filename>` in
`./npu_driver_version.txt`. With the GitHub CLI (`gh`), you can query the latest value directly:
```bash
gh release view --repo intel/linux-npu-driver --json tagName,assets \
  --jq '.tagName + "/" + (.assets[] | select(.name | endswith("-ubuntu2404.tar.gz")) | .name)'
```

## Building with GitHub Workflows
You can also set up GitHub Actions workflows to automate the building and publishing of the images. Please refer to the 
workflow [build-docker-images.yaml](../.github/workflows/build-docker-images.yaml) that is used in this repository to 
push official images to Docker Hub.
