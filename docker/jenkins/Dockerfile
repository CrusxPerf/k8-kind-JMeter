# Extends the official Jenkins image with the CLIs the pipeline needs to
# build images, and create/manage the Kind cluster: docker (talks to the
# host's Docker daemon via a mounted socket - Docker-outside-of-Docker, no
# nested daemon needed), kubectl, and kind itself.
FROM jenkins/jenkins:lts

USER root

ARG KIND_VERSION=0.32.0

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl gnupg \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
    && chmod a+r /etc/apt/keyrings/docker.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends docker-ce-cli \
    && curl -fsSL "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" -o /usr/local/bin/kubectl \
    && chmod +x /usr/local/bin/kubectl \
    && curl -fsSL -o /usr/local/bin/kind "https://kind.sigs.k8s.io/dl/v${KIND_VERSION}/kind-linux-amd64" \
    && chmod +x /usr/local/bin/kind \
    && rm -rf /var/lib/apt/lists/*

# The container runs as root (-u root, for docker.sock access) while the
# jenkins_home volume's files are owned by uid 1000 from earlier runs as the
# default "jenkins" user. Git's dubious-ownership check then refuses to
# recognize any repo/cache under jenkins_home as a real git directory - it
# silently behaves as if no .git exists rather than raising its usual
# "dubious ownership" error, which surfaces instead as a confusing
# "fatal: not in a git directory". Trust everything system-wide so this
# survives container recreation (baked into the image, not runtime state).
RUN git config --system --add safe.directory '*'
