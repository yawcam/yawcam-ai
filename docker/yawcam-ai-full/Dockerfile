
# Define build arguments
ARG DOCKER_USER="yawcam"
ARG YAWCAM_VERSION="latest"

# Use yawcam-ai-cuda as the base image (already includes NVIDIA CUDA 13.3 + Intel OpenVINO/VA-API/NPU drivers on amd64)
FROM ${DOCKER_USER}/yawcam-ai-cuda:${YAWCAM_VERSION}

# Define the argument that Docker Buildx passes automatically
ARG TARGETARCH

# Download all optional AI models (yolov9-t.onnx is bundled in yawcam-ai.jar) and verify SHA-256 checksums
RUN set -e && \
    mkdir -p \
      /files/models/rf-detr-medium \
      /files/models/yolo-v9-compact \
      /files/models/yolo-v9-small \
      /files/models/yolo-v7 \
      /files/models/yolo-v7-tiny \
      /files/models/yolo-v4-tiny && \
    curl -fsSL -o /files/models/rf-detr-medium/rf-detr-m.onnx https://github.com/yawcam/yawcam-ai/releases/download/models/rf-detr-m.onnx && \
    curl -fsSL -o /files/models/yolo-v9-compact/yolov9-c.onnx https://github.com/yawcam/yawcam-ai/releases/download/models/yolov9-c.onnx && \
    curl -fsSL -o /files/models/yolo-v9-small/yolov9-s.onnx https://github.com/yawcam/yawcam-ai/releases/download/models/yolov9-s.onnx && \
    curl -fsSL -o /files/models/yolo-v7/yolov7.weights https://github.com/yawcam/yawcam-ai/releases/download/models/yolov7.weights && \
    curl -fsSL -o /files/models/yolo-v7-tiny/yolov7-tiny.weights https://github.com/yawcam/yawcam-ai/releases/download/models/yolov7-tiny.weights && \
    curl -fsSL -o /files/models/yolo-v4-tiny/yolov4-tiny.weights https://github.com/yawcam/yawcam-ai/releases/download/models/yolov4-tiny.weights && \
    printf '%s\n' \
      "13c58a97aa2ddcf110c7396d0459ac193056d868ece1d3e2f951a500e2b506e9  /files/models/rf-detr-medium/rf-detr-m.onnx" \
      "3441d40b5ef4db4a83f630da6447a4242c5d4c0bdc641603c9cca34211e23a03  /files/models/yolo-v9-compact/yolov9-c.onnx" \
      "9d169e32df3594de8bfb28e89321cd24ea009fb0ebae5acaab6ebe241be1bead  /files/models/yolo-v9-small/yolov9-s.onnx" \
      "4ecf7ca13ec5039ec7b79b0f25b156fda5eaf819d6c2bb6828ba55fe4f928332  /files/models/yolo-v7/yolov7.weights" \
      "06be302b1564f2e2c3e1db1f5ec02477ac05d0ae82405a8c1b2b8e4111101b66  /files/models/yolo-v7-tiny/yolov7-tiny.weights" \
      "cf9fbfd0f6d4869b35762f56100f50ed05268084078805f0e7989efe5bb8ca87  /files/models/yolo-v4-tiny/yolov4-tiny.weights" \
      | sha256sum -c -

# Download additional native libraries for CUDA and OpenVINO support (JavaCPP 1.5.14) and verify SHA-256 checksums
ARG LIB_VERSION="1.5.14"
RUN set -e && \
    LIB_DIR="/files/libs/${LIB_VERSION}" && \
    mkdir -p "${LIB_DIR}" && \
    if [ "$TARGETARCH" = "amd64" ]; then \
      curl -fsSL -o "${LIB_DIR}/cuda-redist-13.3-9.25-1.5.14-linux-x86_64.jar" https://repo1.maven.org/maven2/org/bytedeco/cuda-redist/13.3-9.25-1.5.14/cuda-redist-13.3-9.25-1.5.14-linux-x86_64.jar && \
      curl -fsSL -o "${LIB_DIR}/cuda-redist-cublas-13.3-9.25-1.5.14-linux-x86_64.jar" https://repo1.maven.org/maven2/org/bytedeco/cuda-redist-cublas/13.3-9.25-1.5.14/cuda-redist-cublas-13.3-9.25-1.5.14-linux-x86_64.jar && \
      curl -fsSL -o "${LIB_DIR}/cuda-redist-cudnn-13.3-9.25-1.5.14-linux-x86_64.jar" https://repo1.maven.org/maven2/org/bytedeco/cuda-redist-cudnn/13.3-9.25-1.5.14/cuda-redist-cudnn-13.3-9.25-1.5.14-linux-x86_64.jar && \
      curl -fsSL -o "${LIB_DIR}/opencv-4.14.0-1.5.14-linux-x86_64-gpu.jar" https://repo1.maven.org/maven2/org/bytedeco/opencv/4.14.0-1.5.14/opencv-4.14.0-1.5.14-linux-x86_64-gpu.jar && \
      curl -fsSL -o "${LIB_DIR}/onnxruntime-1.28.0-1.5.14-linux-x86_64-gpu.jar" https://repo1.maven.org/maven2/org/bytedeco/onnxruntime/1.28.0-1.5.14/onnxruntime-1.28.0-1.5.14-linux-x86_64-gpu.jar && \
      curl -fsSL -o "${LIB_DIR}/openvino-2026.2.1-1.5.14-linux-x86_64.jar" https://repo1.maven.org/maven2/org/bytedeco/openvino/2026.2.1-1.5.14/openvino-2026.2.1-1.5.14-linux-x86_64.jar && \
      printf '%s\n' \
        "244c726e449fc18a1f8a710afbf8784812956c074e4bb4ae2c4f4dd6152cdac9  ${LIB_DIR}/cuda-redist-13.3-9.25-1.5.14-linux-x86_64.jar" \
        "4db12819a804ee4b535db70b14ee9dc71ea55bd9e310dd71c43d1d960f11bb64  ${LIB_DIR}/cuda-redist-cublas-13.3-9.25-1.5.14-linux-x86_64.jar" \
        "e78b47977640015c4eabd92a3055329e85e3225a75b9710a78fd9af8eef2db2a  ${LIB_DIR}/cuda-redist-cudnn-13.3-9.25-1.5.14-linux-x86_64.jar" \
        "dd6137c2467a305163a55736276fb59ddb341e2416fdb1fd639d3e839bd91eb6  ${LIB_DIR}/opencv-4.14.0-1.5.14-linux-x86_64-gpu.jar" \
        "a1775c67abc5864dcaa3771eff343be804cd0d0232f0b187e6c9867c15d6167f  ${LIB_DIR}/onnxruntime-1.28.0-1.5.14-linux-x86_64-gpu.jar" \
        "c6ef409820f281b661d9cbbad7cbdad1333b5f89bb10697c7af4275302861b1c  ${LIB_DIR}/openvino-2026.2.1-1.5.14-linux-x86_64.jar" \
        | sha256sum -c -; \
    elif [ "$TARGETARCH" = "arm64" ]; then \
      curl -fsSL -o "${LIB_DIR}/cuda-redist-13.3-9.25-1.5.14-linux-arm64.jar" https://repo1.maven.org/maven2/org/bytedeco/cuda-redist/13.3-9.25-1.5.14/cuda-redist-13.3-9.25-1.5.14-linux-arm64.jar && \
      curl -fsSL -o "${LIB_DIR}/cuda-redist-cublas-13.3-9.25-1.5.14-linux-arm64.jar" https://repo1.maven.org/maven2/org/bytedeco/cuda-redist-cublas/13.3-9.25-1.5.14/cuda-redist-cublas-13.3-9.25-1.5.14-linux-arm64.jar && \
      curl -fsSL -o "${LIB_DIR}/cuda-redist-cudnn-13.3-9.25-1.5.14-linux-arm64.jar" https://repo1.maven.org/maven2/org/bytedeco/cuda-redist-cudnn/13.3-9.25-1.5.14/cuda-redist-cudnn-13.3-9.25-1.5.14-linux-arm64.jar && \
      curl -fsSL -o "${LIB_DIR}/opencv-4.14.0-1.5.14-linux-arm64-gpu.jar" https://repo1.maven.org/maven2/org/bytedeco/opencv/4.14.0-1.5.14/opencv-4.14.0-1.5.14-linux-arm64-gpu.jar && \
      printf '%s\n' \
        "ebd8bbe008fd65959a611813d5390addb7182a5e098a1cdd1046a9c5a0eed7db  ${LIB_DIR}/cuda-redist-13.3-9.25-1.5.14-linux-arm64.jar" \
        "386752a609748e65e089c8c925e026977f656175808eb7f592bcce3668a00d6a  ${LIB_DIR}/cuda-redist-cublas-13.3-9.25-1.5.14-linux-arm64.jar" \
        "8638ed261a76bff094c8f6c1c9fd2792eca7d36aba1ab949b99264b6d857d803  ${LIB_DIR}/cuda-redist-cudnn-13.3-9.25-1.5.14-linux-arm64.jar" \
        "e6c5024e8f57e21655d75632e4e7015544b99e6a7834c20671ffb28cda37b1c3  ${LIB_DIR}/opencv-4.14.0-1.5.14-linux-arm64-gpu.jar" \
        | sha256sum -c -; \
    else \
        echo "Unsupported architecture: $TARGETARCH" && exit 1; \
    fi

# Copy the prepare script, normalize line endings, and make it executable
COPY ./prepare-files.sh /opt/yawcam-ai/prepare-files.sh
RUN sed -i 's/\r$//' /opt/yawcam-ai/prepare-files.sh && chmod +x /opt/yawcam-ai/prepare-files.sh

# Set the working directory
WORKDIR /opt/yawcam-ai

# Expose web UI port
EXPOSE 5995

# Use the console mode as the entrypoint
ENTRYPOINT ["/bin/sh", "-c", "./prepare-files.sh && exec ./YawcamAi-console.sh"]