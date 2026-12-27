# The `python` and `sqlite` adapters' image: the current stable Python, whose
# bundled SQLite is the one the `sqlite` column reports.
#
# - It's a Dockerfile rather than a Compose `image:` so `python` and `sqlite`
#   share one pin, which Renovate bumps in the same `research` PR as every
#   other 3.x Python (`docker/db`, `docker/xml-schema`).
FROM python:3.15.3-slim-bookworm@sha256:d774b04182cb28e408cc2857045ca7de23fcd4e813e901ea7c7038c0f43c8017
