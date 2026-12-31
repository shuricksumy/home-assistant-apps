ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.0.1@sha256:77bd98ec1300ff6f23ddd35856b57bcc99d692c66a9200456cc5dbf3c46ce944
FROM ${BUILD_FROM}

RUN apk add --no-cache \
    nginx \
    gettext

COPY rootfs /

# Required, not redundant: these are tracked without the executable bit, and s6
# silently ignores a service script it cannot execute.
RUN chmod a+x /etc/services.d/nginx/run \
    && chmod a+x /etc/services.d/nginx/finish

LABEL \
    io.hass.name="Frigate Yard Stats Proxy" \
    io.hass.description="Frigate yard activity and vehicle reports, in your Home Assistant sidebar" \
    io.hass.type="addon"
