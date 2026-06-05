FROM debian:bookworm

WORKDIR /opt/odoo

COPY ./odoo/setup ./setup
COPY ./odoo/debian ./debian

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        python3-debugpy \
        postgresql-client && \
    ./setup/debinstall.sh && \
    rm -rf /var/lib/apt/lists/*

CMD ["python3", "-m", "debugpy", "--listen", "0.0.0.0:5678", "/opt/odoo/odoo-bin", "-c", "/etc/odoo/odoo.conf"]

