# Pre-baked sshuttle image. The default kubectl-sshuttle flow used to
# `apt-get install` + `pip install sshuttle` at pod startup, which:
#   1. requires root in the pod
#   2. pulls in network at first start (slow + flaky on locked-down VPCs)
#   3. needs an `apt-get` that supports the python image's debian release
#
# This image bakes sshuttle in and runs as a non-root user (uid=1001).
#
# Alpine base: the sshuttle server side is pure-stdlib python, so musl is
# fine, and it carries far fewer OS packages than debian-slim (0 HIGH/CRITICAL
# CVEs vs ~47 unfixed on python:3.x-slim at the time of writing).
#
# Base is pinned by digest for reproducible builds; `apk upgrade` still
# pulls in OS security fixes published after that digest. Bump both the tag
# and digest via:
#   docker buildx imagetools inspect python:3.14-alpine
FROM python:3.14-alpine@sha256:612257d84643cd0004760235eac1b33ca0b4b7d45910a9644033020e9a316487
ARG SSHUTTLE_VERSION=2.0.0
RUN apk upgrade --no-cache && \
    pip install --no-cache-dir "sshuttle==${SSHUTTLE_VERSION}" && \
    pip uninstall -y pip && \
    addgroup -S -g 1001 sshuttle && \
    adduser  -S -u 1001 -G sshuttle -h /home/sshuttle sshuttle
USER sshuttle
WORKDIR /home/sshuttle

# Default: idle so kubectl exec can attach. The actual sshuttle server is
# launched per-session by the local sshuttle (or rushtle) client.
CMD ["sh", "-c", "touch /tmp/ready && exec sleep infinity"]
