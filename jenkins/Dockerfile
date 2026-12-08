FROM jenkins/jenkins:lts
USER root
RUN apt-get update && \
    apt-get install -y docker.io python3 python3-pip && \
    pip3 install --break-system-packages bandit && \
    rm -rf /var/lib/apt/lists/*
