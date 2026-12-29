FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

RUN apt-get update \
    && apt-get install -y curl jq sqlite3 \
    && curl -o /usr/bin/pdsadmin --silent https://raw.githubusercontent.com/bluesky-social/pds/refs/heads/main/pdsadmin.sh \
    && chmod +x /usr/bin/pdsadmin
