# syntax=docker/dockerfile:1

ARG DEBIAN_VERSION=trixie


FROM debian:${DEBIAN_VERSION}-slim
ENV DEBIAN_FRONTEND=noninteractive

ARG TARGETARCH
ARG KUBECTL_VERSION=1.37.3
ARG HELM_VERSION=4.3.2
ARG YQ_VERSION=4.54.3
ARG SENTRY_VERSION=4.0.1

# libatomic1 is required by the sentry binary.
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
    bash \
    ca-certificates \
    curl \
    gettext-base \
    git \
    jq \
    libatomic1 \
    openssh-client \
    sudo \
    && rm -rf /var/lib/apt/lists/*

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN curl -fsSLo /usr/local/bin/kubectl "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl" \
    && echo "$(curl -fsSL "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256")  /usr/local/bin/kubectl" | sha256sum -c - \
    && chmod +x /usr/local/bin/kubectl \
    && kubectl version --client

RUN cd /tmp \
    && curl -fsSLO "https://get.helm.sh/helm-v${HELM_VERSION}-linux-${TARGETARCH}.tar.gz" \
    && curl -fsSL "https://get.helm.sh/helm-v${HELM_VERSION}-linux-${TARGETARCH}.tar.gz.sha256sum" | sha256sum -c - \
    && tar -xzf "helm-v${HELM_VERSION}-linux-${TARGETARCH}.tar.gz" -C /usr/local/bin --strip-components=1 "linux-${TARGETARCH}/helm" \
    && rm "helm-v${HELM_VERSION}-linux-${TARGETARCH}.tar.gz" \
    && helm version

# Column 19 of yq's checksums file is SHA-256 (see checksums_hashes_order in the release).
RUN curl -fsSLo /usr/local/bin/yq "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/yq_linux_${TARGETARCH}" \
    && echo "$(curl -fsSL "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/checksums" | awk -v f="yq_linux_${TARGETARCH}" '$1==f{print $19}')  /usr/local/bin/yq" | sha256sum -c - \
    && chmod +x /usr/local/bin/yq \
    && yq --version

# Sentry publishes checksums in its release registry, not on the GitHub release.
RUN case "${TARGETARCH}" in amd64) arch=x64 ;; *) arch="${TARGETARCH}" ;; esac \
    && asset="sentry-linux-${arch}.gz" \
    && curl -fsSLo "/tmp/${asset}" "https://github.com/getsentry/toolkit/releases/download/cli@${SENTRY_VERSION}/${asset}" \
    && echo "$(curl -fsSL "https://release-registry.services.sentry.io/apps/sentry/${SENTRY_VERSION}" | jq -r --arg f "${asset}" '.files[$f].checksums["sha256-hex"]')  /tmp/${asset}" | sha256sum -c - \
    && gunzip -c "/tmp/${asset}" > /usr/local/bin/sentry \
    && rm "/tmp/${asset}" \
    && chmod +x /usr/local/bin/sentry \
    && sentry --version

RUN groupadd -r user \
    && useradd -r -g user -G sudo user \
    && mkdir -p /home/user \
    && mkdir -p /builds \
    && chown -R user:user /home/user \
    && chown -R user:user /builds \
    && echo 'user ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

USER user
WORKDIR /home/user

ENV SENTRY_CLI_NO_TELEMETRY=1

CMD ["bash"]
