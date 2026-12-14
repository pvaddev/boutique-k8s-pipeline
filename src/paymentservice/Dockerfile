# install dependencies
FROM node:24-bookworm-slim@sha256:d6aa754f16b3197301076f047b5def2f02ea1dbbc2ca920407d46d7ec7f87b20 AS build
RUN apt-get update && apt-get install -y --no-install-recommends tini
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts

# runtime
FROM gcr.io/distroless/nodejs24-debian12:nonroot@sha256:14d42e2511532589a7c7e01a753667a74fcc96266e137e8125006b87b0c32d0a
WORKDIR /app
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /usr/bin/tini-static /tini
COPY proto ./proto
COPY index.js server.js charge.js logger.js ./
ENV NODE_ENV=production
ENV PORT=50051
ENV DISABLE_PROFILER=1
EXPOSE 50051
USER 65532
ENTRYPOINT ["/tini", "--", "/nodejs/bin/node"]
CMD ["index.js"]
