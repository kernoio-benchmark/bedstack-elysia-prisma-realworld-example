# Multi-stage Dockerfile for Conduit Backend (Bun + Prisma)

# Stage 1: Dependencies and Build
FROM oven/bun:1-alpine AS builder

WORKDIR /app

# Copy package files
COPY package.json bun.lockb* ./

# Install all dependencies (including devDependencies for build)
RUN bun install --frozen-lockfile

# Copy source code and configuration
COPY . .

# Generate Prisma client
RUN bun run db:generate

# Build the application
RUN bun run build

# Stage 2: Production Runtime
FROM oven/bun:1-alpine AS runner

WORKDIR /app

# Set production environment
ENV NODE_ENV=production

# Create non-root user
RUN addgroup -g 1001 -S bunuser && \
    adduser -S bunuser -u 1001

# Copy package files
COPY package.json bun.lockb* ./

# Install production dependencies only
RUN bun install --frozen-lockfile --production && \
    rm -rf /root/.bun/install/cache

# Copy built application from builder
COPY --from=builder /app/dist ./dist

# Copy Prisma schema and generated client
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/generated ./generated

# Change ownership to non-root user
RUN chown -R bunuser:bunuser /app

# Switch to non-root user
USER bunuser

# Expose default port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD bun --eval "fetch('http://localhost:3000').then(() => process.exit(0)).catch(() => process.exit(1))"

# Start the application
CMD ["bun", "run", "preview"]
