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

COPY requirements.txt /tmp/requirements.txt

# Install each app from requirements.txt in its own venv, using the lines
# marked "constraint" as pip constraints to pin some of their dependencies.
RUN pipx ensurepath --global \
    && sed -n -e 's/#[[:space:]]*constraint[[:space:]]*$//p' /tmp/requirements.txt > /tmp/constraints.txt \
    && sed -e '/#[[:space:]]*constraint[[:space:]]*$/d' -e 's/#.*//' /tmp/requirements.txt \
    | xargs -n 1 pipx install --global --pip-args=--constraint=/tmp/constraints.txt \
    && rm -f /tmp/requirements.txt /tmp/constraints.txt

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
