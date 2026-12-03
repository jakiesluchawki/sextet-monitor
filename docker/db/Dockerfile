FROM postgres:17.11-bookworm
# PGDG moves superseded package versions out of its live repository.
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && echo 'deb [signed-by=/usr/local/share/keyrings/postgres.gpg.asc] https://apt-archive.postgresql.org/pub/repos/apt bookworm-pgdg-archive main' > /etc/apt/sources.list.d/pgdg-archive.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        postgresql-17-postgis-3=3.6.4+dfsg-2.pgdg12+1 \
        postgresql-17-postgis-3-scripts=3.6.4+dfsg-2.pgdg12+1 \
    && rm -f /etc/apt/sources.list.d/pgdg-archive.list \
    && rm -rf /var/lib/apt/lists/*
COPY 10-roles.sh /docker-entrypoint-initdb.d/10-roles.sh
