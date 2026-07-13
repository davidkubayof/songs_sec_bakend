FROM oven/bun:1.3.14 AS builder

WORKDIR /app/

COPY package.json ./

RUN bun install

COPY src ./src

RUN bun run build

FROM oven/bun:1.3.14

WORKDIR /app/

COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

ENV PORT=3000
EXPOSE 3000

CMD ["bun", "dist/index.js"]
