FROM odoo:17.0

# (opcional pero recomendable) herramientas para compilar wheels si alguna lib lo requiere
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential python3-dev libxml2-dev libxslt1-dev libffi-dev libssl-dev libpq-dev \
 && rm -rf /var/lib/apt/lists/*

COPY docker/odoo/requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt
