# The XML Schema adapter's image: the pinned Python image plus `xmlschema`,
# installed at build time so a run needs no network.
#
# - The same stable Python as `docker/db/`, not the `python` service's release
#   candidate, so the results never rest on a pre-release interpreter.
FROM python:3.15.3-slim-bookworm@sha256:d774b04182cb28e408cc2857045ca7de23fcd4e813e901ea7c7038c0f43c8017

COPY requirements.txt /tmp/requirements.txt

# Exactly the hashed versions, and nothing they'd pull in unlisted.
RUN pip install --no-cache-dir --no-deps --require-hashes \
  --requirement /tmp/requirements.txt
