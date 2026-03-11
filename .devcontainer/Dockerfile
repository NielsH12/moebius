FROM ros:jazzy-ros-base

# Give the ubuntu user passwordless sudo
RUN apt-get update && apt-get install -y sudo \
    && echo "ubuntu ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/ubuntu \
    && chmod 0440 /etc/sudoers.d/ubuntu