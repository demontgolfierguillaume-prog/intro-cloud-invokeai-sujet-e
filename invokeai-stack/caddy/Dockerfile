ARG CADDY_TAG=2.11.9
FROM caddy:${CADDY_TAG}-builder-alpine AS builder

RUN xcaddy build \
    --with github.com/mholt/caddy-ratelimit

FROM caddy:${CADDY_TAG}-alpine

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
