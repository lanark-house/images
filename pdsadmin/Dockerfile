FROM ubuntu:noble@sha256:541f4bc68ba6724c7bbf055e3f8e9fd1be134f690a5521a22e7904249ed82f09

RUN apt-get update \
    && apt-get install -y curl jq sqlite3 \
    && curl -o /usr/bin/pdsadmin --silent https://raw.githubusercontent.com/bluesky-social/pds/8b29654df2c6b72e6bac7f8e4afada535528d888/pdsadmin.sh \
    && chmod +x /usr/bin/pdsadmin
