ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.1.0@sha256:12efac251f2377a6737681f937b537b1b56a3a08bfadbe08a0f02e06b8479d96
FROM ${BUILD_FROM}

RUN apk add --no-cache \
    nginx \
    gettext \
    curl

COPY rootfs /

# Required, not redundant: these are tracked without the executable bit, and s6
# silently ignores a service script it cannot execute.
RUN chmod a+x /etc/services.d/nginx/run \
    && chmod a+x /etc/services.d/nginx/finish

LABEL \
    io.hass.name="Bluetooth Web Snapclient Proxy" \
    io.hass.description="Pair Bluetooth speakers and run Snapcast players on another machine, from your Home Assistant sidebar" \
    io.hass.type="addon"
