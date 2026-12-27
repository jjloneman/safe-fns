# The Ruby adapter's image: the pinned official Ruby image plus the gems in
# `Gemfile.lock` (Rails' ActiveModel, and syntax_tree for formatting),
# installed at build time so a run needs no network.
FROM ruby:4.0.10-slim-bookworm@sha256:dc55d62d20a2260a19b16a2a74d12ee2adff854401b132ed3e4d44b15f0d1662

WORKDIR /gems

COPY Gemfile Gemfile.lock ./

# `json` builds a native extension; RubyGems downloads retry, so a blip
# doesn't fail the build.
RUN apt-get update \
  && apt-get install --yes --no-install-recommends build-essential \
  && bundle config set --global frozen true \
  && bundle install --retry 3 \
  && apt-get purge --yes --auto-remove build-essential \
  && rm --recursive --force /var/lib/apt/lists/*
