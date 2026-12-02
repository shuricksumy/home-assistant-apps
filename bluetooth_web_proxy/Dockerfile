ARG BUILD_FROM=ghcr.io/hassio-addons/base:21.1.1@sha256:862209aff748649e600fc995449849739edc9777e28ffd0b24cf37bc4f39e9fd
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
