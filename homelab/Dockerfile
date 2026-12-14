# The web image upstream publishes is built from `backend/` alone, and the
# docker-compose setup it is designed for mounts the repository's `frontend/` at
# `/frontend` — `settings.STATICFILES_DIRS` points at `../frontend/static` and
# `../frontend/builds`. Without that tree, `collectstatic` collects only Django's
# own assets (166 files) and every page that uses the Vue bundle or a vendor CSS
# dies with:
#
#   ValueError: Missing staticfiles manifest entry for
#   'vendor/css/sweetalert2.min.css'
#
# Both directories are committed in this repository (`frontend/static`, and
# `frontend/builds` as the prebuilt webpack output, which is why the compose file
# can run with WEBPACK_LOADER_ENABLED=False), so the image is made self-contained
# by copying them over a stage built from upstream's Dockerfile.
#
# Usage (see .github/workflows/homelab-web.yaml):
#   docker build -f backend/Dockerfile         -t obico-web-base backend
#   docker build -f homelab/Dockerfile         -t obico-web \
#     --build-arg BASE=obico-web-base .
ARG BASE=ghcr.io/thespaghettidetective/obico-web:release
FROM ${BASE}

COPY frontend/ /frontend
