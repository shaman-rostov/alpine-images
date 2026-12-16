# The official uptime-kuma image with fixed releases of npm packages it still bundles:
# cross-spawn (CVE-2026-137197, CVE-2026-137198) and jsonata (CVE-2026-77414, CVE-2026-77415).
# Delete this image and go back to upstream once an upstream release ships them.
FROM louislam/uptime-kuma:2.5.13-slim@sha256:4028be66c425621731407e992343d486f7b74e4e28956de032ce85552285beaa
USER root
RUN set -eu; \
    swap() { \
      name=$1; old=$2; new=$3; found=0; \
      cd /tmp; tgz=$(npm pack --silent "$name@$new"); \
      for pkg in $(find /app/node_modules /usr/local/lib/node_modules -path "*/node_modules/$name/package.json"); do \
        grep -q "\"version\": \"$old\"" "$pkg" || continue; \
        dir=$(dirname "$pkg"); find "$dir" -mindepth 1 -maxdepth 1 ! -name node_modules -exec rm -rf {} +; \
        tar -xzf "/tmp/$tgz" -C "$dir" --strip-components=1 --no-same-owner; found=$((found+1)); \
      done; \
      rm "/tmp/$tgz"; [ "$found" -gt 0 ] || { echo "$name@$old not found: upstream changed, revisit this image"; exit 1; }; \
    }; \
    swap cross-spawn 7.0.6 7.1.2; \
    swap jsonata 2.2.0 2.2.1; \
    rm -rf /root/.npm
