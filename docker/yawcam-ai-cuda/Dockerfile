# Use NVIDIA CUDA 13.3 base image on Ubuntu 24.04 LTS
FROM nvidia/cuda:13.3.1-base-ubuntu24.04

# Define the argument that Docker Buildx passes automatically
ARG TARGETARCH

# Install necessary tools and dependencies
# We also install ca-certificates to ensure SSL downloads work
RUN DEBIAN_FRONTEND=noninteractive apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    alsa-utils \
    ca-certificates \
    curl \
    libasound2-dev \
    libgomp1 \
    libgtk2.0-0 \
    libpulse0 \
    libva-drm2 \
    libx11-6 \
    libxtst6 \
    ocl-icd-libopencl1 \
    tzdata \
    unzip \
    v4l-utils \
    && rm -rf /var/lib/apt/lists/*

# Intel driver build arguments (used on amd64 only)
ARG INTEL_GPU_DRIVER="default"
ARG NPU_DRIVER_RELEASE

# Install Intel GPU (OpenCL, Level Zero, VA-API/QSV) and Intel NPU user-space drivers on amd64
# Placed before downloading Yawcam Ai so Docker caches this layer across app releases
RUN if [ "$TARGETARCH" = "amd64" ]; then \
      set -e; \
      if [ -z "$NPU_DRIVER_RELEASE" ]; then \
        echo "Error: NPU_DRIVER_RELEASE build argument must be set." && exit 1; \
      fi; \
      DEBIAN_FRONTEND=noninteractive apt-get update; \
      if [ "$INTEL_GPU_DRIVER" = "modern" ]; then \
        DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends gnupg && \
        curl -fsSL https://repositories.intel.com/gpu/intel-graphics.key | gpg --dearmor --output /usr/share/keyrings/intel-graphics.gpg && \
        echo "deb [arch=amd64 signed-by=/usr/share/keyrings/intel-graphics.gpg] https://repositories.intel.com/gpu/ubuntu noble client" > /etc/apt/sources.list.d/intel-gpu-noble.list && \
        DEBIAN_FRONTEND=noninteractive apt-get update && \
        DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
          intel-media-va-driver \
          intel-opencl-icd \
          libmfx-gen1.2 \
          libtbb12 \
          libvpl2 \
          libze-intel-gpu1 \
          libze1; \
      elif [ "$INTEL_GPU_DRIVER" = "default" ]; then \
        DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
          intel-media-va-driver \
          intel-opencl-icd \
          libmfx1 \
          libmfx-gen1.2 \
          libtbb12 \
          libvpl2 \
          libze1; \
      else \
        echo "Error: Unsupported INTEL_GPU_DRIVER: $INTEL_GPU_DRIVER (use 'default' or 'modern')" && exit 1; \
      fi; \
      mkdir -p /tmp/intel-npu && \
      curl -fsSL -o /tmp/intel-npu.tar.gz "https://github.com/intel/linux-npu-driver/releases/download/${NPU_DRIVER_RELEASE}" && \
      tar -xzf /tmp/intel-npu.tar.gz -C /tmp/intel-npu && \
      DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        /tmp/intel-npu/intel-driver-compiler-npu_*.deb \
        /tmp/intel-npu/intel-fw-npu_*.deb \
        /tmp/intel-npu/intel-level-zero-npu_*.deb && \
      rm -rf /tmp/intel-npu /tmp/intel-npu.tar.gz /var/lib/apt/lists/*; \
    fi

# Define the build argument with a default value of "latest"
ARG YAWCAM_VERSION="latest"

# Download the correct file based on architecture and version
RUN echo "Building version $YAWCAM_VERSION for architecture: $TARGETARCH" && \
    if [ "$YAWCAM_VERSION" = "latest" ]; then \
      DOWNLOAD_URL="https://github.com/yawcam/yawcam-ai/releases/${YAWCAM_VERSION}/download"; \
    else \
      DOWNLOAD_URL="https://github.com/yawcam/yawcam-ai/releases/download/${YAWCAM_VERSION}"; \
    fi && \
    if [ "$TARGETARCH" = "amd64" ]; then \
        DOWNLOAD_URL="${DOWNLOAD_URL}/yawcam-ai-linux-x64.zip"; \
    elif [ "$TARGETARCH" = "arm64" ]; then \
        DOWNLOAD_URL="${DOWNLOAD_URL}/yawcam-ai-linux-aarch64.zip"; \
    else \
        echo "Unsupported architecture: $TARGETARCH" && exit 1; \
    fi && \
    # Download to /tmp and unzip \
    curl -fsSL -o /tmp/yawcam-ai.zip "$DOWNLOAD_URL" && \
    unzip /tmp/yawcam-ai.zip -d /opt && \
    # Cleanup \
    rm -rf /tmp/yawcam-ai.zip && \
    # Add file to enable container mode \
    echo -n "" > /opt/yawcam-ai/.container-mode && \
    # Ensure the script is executable \
    chmod +x /opt/yawcam-ai/YawcamAi.sh && \
    chmod +x /opt/yawcam-ai/YawcamAi-console.sh

# Add Tailscale CLI
ARG TS_VERSION
RUN if [ -z "$TS_VERSION" ]; then echo "Error: TS_VERSION build argument must be set." && exit 1; fi && \
    echo "Adding Tailscale CLI version $TS_VERSION for architecture: $TARGETARCH" && \
    if [ "$TARGETARCH" = "amd64" ]; then \
        curl -fsSL https://pkgs.tailscale.com/stable/tailscale_${TS_VERSION}_amd64.tgz | tar xzf - --strip-components=1 -C /usr/local/bin tailscale_${TS_VERSION}_amd64/tailscale; \
    elif [ "$TARGETARCH" = "arm64" ]; then \
        curl -fsSL https://pkgs.tailscale.com/stable/tailscale_${TS_VERSION}_arm64.tgz | tar xzf - --strip-components=1 -C /usr/local/bin tailscale_${TS_VERSION}_arm64/tailscale; \
    else \
        echo "Unsupported architecture: $TARGETARCH" && exit 1; \
    fi

# Set the working directory
WORKDIR /opt/yawcam-ai

# Expose web UI port
EXPOSE 5995

# Use the console mode as the entrypoint
ENTRYPOINT ["./YawcamAi-console.sh"]