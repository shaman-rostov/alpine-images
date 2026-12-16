# The official element-web image with Alpine's fixed packages applied (busybox CVE-2026-140044).
# Delete this image and go back to upstream once an upstream release ships them.
FROM vectorim/element-web:v1.12.37@sha256:c2b5003ba626200e03064a1d4abbd8328e332a7352f125956fe57f085709ab8a
USER root
RUN apk upgrade --no-cache
USER nginx
