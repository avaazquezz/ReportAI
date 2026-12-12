# ── Builder stage: full install (build needs devDependencies: tailwind, gsap) ─
FROM node:22-alpine@sha256:2dcba0c1231f6aeb65339ab6c76a46f4c1e5f697de5a48243abdcbf50edbc498 AS builder

WORKDIR /app

# npm ci runs `postinstall: nuxt prepare`, which needs the source present —
# so copy everything before installing instead of the usual lockfile-first split.
COPY . .

RUN npm ci && npm run build

# ── Runtime stage: only the self-contained Nitro output, non-root user ───────
FROM node:22-alpine@sha256:2dcba0c1231f6aeb65339ab6c76a46f4c1e5f697de5a48243abdcbf50edbc498 AS runtime

WORKDIR /app

COPY --from=builder /app/.output ./.output

# The server runs on plain `node`: the npm, npx and corepack the base image ships are never used
# here, and their bundled dependencies (cross-spawn, tar…) were most of what scanners flagged.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
        /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
    && addgroup -S appgroup && adduser -S appuser -G appgroup \
    && chown -R appuser:appgroup /app

USER appuser

ENV NUXT_PUBLIC_API_BASE=/api

# alpine ships wget (busybox), not curl
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -q --spider http://localhost:3000/ || exit 1

CMD ["node", ".output/server/index.mjs"]
