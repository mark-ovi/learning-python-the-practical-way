# Use official slim python base
FROM python:3.14-slim

# avoid prompts during apt
ENV DEBIAN_FRONTEND=noninteractive

# Install common build tools and git
RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    git \
    build-essential \
    curl \
    ca-certificates \
    wget \
    sudo \
  && rm -rf /var/lib/apt/lists/*

# Create a non-root user for VS Code Remote - use uid 1000 for convenience
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=1000

RUN groupadd --gid $USER_GID $USERNAME \
  && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
  && usermod -aG sudo $USERNAME \
  && echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
  && chmod 0440 /etc/sudoers.d/$USERNAME

# Set working dir
WORKDIR /workspace

# Ensure pip, venv available; create a default venv owner will re-use
RUN python -m pip install --upgrade pip setuptools virtualenv

# Expose port for dev server
EXPOSE 8000

# Switch to non-root user
USER $USERNAME

# Default entry (VS Code handles launching)
CMD [ "sleep", "infinity" ]
