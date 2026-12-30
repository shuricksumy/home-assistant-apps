ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.0.1@sha256:77bd98ec1300ff6f23ddd35856b57bcc99d692c66a9200456cc5dbf3c46ce944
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
