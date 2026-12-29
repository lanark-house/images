FROM ubuntu:noble

RUN apt-get update \
    && apt-get install -y curl jq sqlite3 \
    && curl -o /usr/bin/pdsadmin --silent https://raw.githubusercontent.com/bluesky-social/pds/refs/heads/main/pdsadmin.sh \
    && chmod +x /usr/bin/pdsadmin
