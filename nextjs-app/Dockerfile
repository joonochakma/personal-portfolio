# Stage 0: Pull Lambda Web Adapter
FROM --platform=linux/amd64 public.ecr.aws/awsguru/aws-lambda-adapter:1.0.0 AS adapter

# Stage 1: Install production dependencies
FROM --platform=linux/amd64 node:22-alpine AS base
# Require the Alpine BusyBox security fixes in every Node stage.
RUN apk add --no-cache --upgrade 'busybox>=1.38.0-r13'

FROM base AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Stage 2: Build the Next.js application
FROM base AS builder
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Stage 3: Production runner using standalone output
FROM base AS runner
WORKDIR /app

# Copy Lambda Web Adapter
COPY --from=adapter --chmod=0555 /lambda-adapter /opt/extensions/lambda-adapter

ENV NODE_ENV=production
ENV PORT=3000
ENV AWS_LWA_PORT=3000

# Copy the standalone server bundle
COPY --from=builder /app/.next/standalone ./

# Copy static assets
COPY --from=builder /app/.next/static ./.next/static

# Copy public assets
COPY --from=builder /app/public ./public

# Keep the deployed application root-owned/readable, with only the
# Next.js runtime cache writable by the standard node image user.
RUN mkdir -p .next/cache && chown -R node:node .next/cache && chmod 0755 .next/cache

USER node

EXPOSE 3000

CMD ["node", "server.js"]
