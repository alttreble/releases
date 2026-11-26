# Static, read-only 3D model viewer: nginx + the Online 3D Viewer engine
# (https://github.com/kovacsv/Online3DViewer, MIT). Pinned and checksummed.
FROM nginx:1.29-alpine

ARG O3DV_VERSION=0.18.0
ARG O3DV_SHA256=866f3a584b44e15d55bab4d88fbb169b7ac2bde6bedb2e1658b9f6bd74f4dfdf

RUN wget -qO /tmp/o3dv.zip \
      "https://github.com/kovacsv/Online3DViewer/releases/download/${O3DV_VERSION}/o3dv.zip" \
 && echo "${O3DV_SHA256}  /tmp/o3dv.zip" | sha256sum -c - \
 && mkdir -p /usr/share/nginx/html/o3dv \
 && unzip -q /tmp/o3dv.zip o3dv.min.js o3dv.license.md -d /usr/share/nginx/html/o3dv \
 && rm /tmp/o3dv.zip

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
