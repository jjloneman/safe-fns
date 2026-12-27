# The database adapters' image: the pinned official Python image plus the
# drivers in `requirements.txt`, installed at build time so a run needs no
# network beyond its own database.
FROM python:3.15.3-slim-bookworm@sha256:d774b04182cb28e408cc2857045ca7de23fcd4e813e901ea7c7038c0f43c8017

COPY docker/db/requirements.txt /tmp/requirements.txt

# Every package and its hash are pinned, so the install can't drift.
RUN pip install --no-cache-dir --require-hashes --requirement /tmp/requirements.txt
