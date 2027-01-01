FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    coreutils=9.11-r3 \
    curl=8.24.0-r0 \
    dasel=3.11.2-r0 \
    gawk=5.3.2-r2 \
    git=2.56.1-r0 \
    grep=3.12-r0 \
    jq=1.8.2-r0 \
    npm=12.2.3-r0 \
    pipx=1.18.16-r0 \
    py3-pip=26.2.1-r1 \
    python3=3.14.11-r0 \
    yq-go=4.54.1-r1 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

COPY pipx /tmp/pipx

# Each pipx/*/requirements.txt is a pip-compile lock, with hashes, of the
# requirements.in next to it. Install the pip of pipx's shared venv, then each
# app in its own venv. --require-hashes fails the build if a package is missing
# from the lock. The shared venv is created first because pipx passes
# --pip-args to its creation too, and pip is only in the _shared lock. The pip
# backend is explicit because pipx would switch to uv if it were installed.
RUN pipx ensurepath --global \
    && pipx upgrade-shared --global --pip-args="--no-cache-dir --require-hashes --constraint=/tmp/pipx/_shared/requirements.txt" \
    && for app in /tmp/pipx/[!_]*/; do \
        pipx install --backend=pip --global --pip-args="--no-cache-dir --require-hashes --constraint=${app}requirements.txt" "$(sed -e 's/#.*//' -e '/^[[:space:]]*$/d' "${app}requirements.in")" || exit 1; \
    done \
    && rm -rf /tmp/pipx

COPY package.json package-lock.json /opt/npm/

WORKDIR /opt/npm

# Install the exact dependency tree from package-lock.json (including the
# overrides in package.json), then link the commands of the packages listed in
# package.json into npm's global bin directory, where npx finds them without
# network access.
RUN npm ci --omit=dev --ignore-scripts --no-audit --no-fund \
    && npm cache clean --force \
    && jq -r '.dependencies | keys[] | "node_modules/\(.)/package.json"' package.json \
    | xargs jq -r 'if (.bin | type) == "string" then .name | sub("^@[^/]+/"; "") elif (.bin | type) == "object" then .bin | keys[] else empty end' \
    | while read -r bin; do ln -s "/opt/npm/node_modules/.bin/${bin}" "$(npm prefix -g)/bin/${bin}"; done

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
