ARG BUILD_FROM=ghcr.io/hassio-addons/base:21.0.5
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Baby Buddy commit to install. To ship newer code, change this together with
# `version` in config.yaml (see how_to_release.md). Use a commit, not a branch:
# Docker caches the download, so a branch name would keep installing old code.
ARG BABYBUDDY_REF=ef2fe662dfd9944938acb36a6d1f898b25c2375f

VOLUME ["/run"]

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN \
  echo "**** downloading babybuddy ${BABYBUDDY_REF} ****" && \
  mkdir -p /app/babybuddy && \
  curl -fsSL "https://github.com/joeShuff/babybuddy/archive/${BABYBUDDY_REF}.tar.gz" \
    | tar xz -C /app/babybuddy --strip-components=1

# hadolint ignore=DL3003
RUN apk upgrade --no-cache && apk add --no-cache musl libcrypto3 libssl3

# hadolint ignore=DL3003
RUN \
  echo "**** install build packages ****" && \
  apk add --no-cache --virtual=build-dependencies \
  build-base \
  curl \
  jpeg-dev \
  libffi-dev \
  libxml2-dev \
  libxslt-dev \
  mariadb-dev \
  postgresql-dev \
  python3-dev \
  zlib-dev

# hadolint ignore=DL3003
RUN \
  echo "**** install runtime packages ****" && \
  apk add --no-cache \
  jpeg \
  libffi \
  libpq \
  libxml2 \
  libxslt \
  mariadb-connector-c \
  py3-mysqlclient \
  py3-pip \
  python3 \
  nginx \
  rust \
  cargo

# Define PATH_MAX before including necessary headers
RUN echo '#define PATH_MAX 4096' >> /usr/include/limits.h

# Install dependencies
RUN echo "**** installing ****" && \
  cd /app/babybuddy && \
  pip3 install -U --no-cache-dir pip && \
  CFLAGS="-DPATH_MAX=4096" pip install -U --ignore-installed --prefer-binary -r requirements.txt && \
  pip install -U --no-cache-dir https://github.com/zachfeldman/babybuddy-books/archive/refs/heads/main.tar.gz

RUN \
  echo "**** cleanup ****" && \
  apk del --purge \
  build-dependencies && \
  rm -rf \
  /etc/nginx \
  /opt/build \
  /opt/index.html \
  /opt/package.sh \
  /opt/src \
  /opt/static \
  /opt/stylesheets \
  /opt/.[!.]* \
  /opt/*.md \
  /opt/nodemon.json \
  /opt/kustomization.yaml \
  /opt/kubernetes \
  /opt/docker \
  /opt/docs \
  /root/.cache \
  /root/.config \
  /root/.npmrc \
  /root/.node-gyp \
  /root/.npm \
  /tmp/.[!.]* \
  /tmp/* \
  /usr/lib/node_modules \
  /usr/local/share/.cache

COPY root /

# Build arguments
ARG BUILD_VERSION

# Labels
LABEL \
  io.hass.name="${BUILD_NAME}" \
  io.hass.description="${BUILD_DESCRIPTION}" \
  io.hass.arch="${BUILD_ARCH}" \
  io.hass.type="addon" \
  io.hass.version=${BUILD_VERSION}
