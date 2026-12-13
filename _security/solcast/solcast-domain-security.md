---
api_specs:
- filename: solcast-aggregations-api-openapi.yml
  format: yaml
  label: Solcast Aggregations API
  slug: solcast-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-aggregations-api-openapi.yml
- filename: solcast-forecast-data-api-openapi.yml
  format: yaml
  label: Solcast Forecast Data API
  slug: solcast-forecast-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-forecast-data-api-openapi.yml
- filename: solcast-historic-data-api-openapi.yml
  format: yaml
  label: Solcast Historic Data API
  slug: solcast-historic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-historic-data-api-openapi.yml
- filename: solcast-live-data-api-openapi.yml
  format: yaml
  label: Solcast Live Data API
  slug: solcast-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-live-data-api-openapi.yml
- filename: solcast-pv-power-sites-api-openapi.yml
  format: yaml
  label: Solcast PV Power Sites API
  slug: solcast-pv-power-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-pv-power-sites-api-openapi.yml
- filename: solcast-tmy-data-api-openapi.yml
  format: yaml
  label: Solcast TMY Data API
  slug: solcast-tmy-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-tmy-data-api-openapi.yml
- filename: solcast-forecast-api-openapi.yml
  format: yaml
  label: Solcast Forecast API
  slug: solcast-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-forecast-api-openapi.yml
- filename: solcast-geographic-api-openapi.yml
  format: yaml
  label: Solcast Geographic API
  slug: solcast-geographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-geographic-api-openapi.yml
- filename: solcast-grid-aggregations-api-openapi.yml
  format: yaml
  label: Solcast Grid Aggregations API
  slug: solcast-grid-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-grid-aggregations-api-openapi.yml
- filename: solcast-historic-api-openapi.yml
  format: yaml
  label: Solcast Historic API
  slug: solcast-historic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-historic-api-openapi.yml
- filename: solcast-live-api-openapi.yml
  format: yaml
  label: Solcast Live API
  slug: solcast-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-live-api-openapi.yml
- filename: solcast-resources-api-openapi.yml
  format: yaml
  label: Solcast Resources API
  slug: solcast-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-resources-api-openapi.yml
- filename: solcast-schedule-api-openapi.yml
  format: yaml
  label: Solcast Schedule API
  slug: solcast-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-schedule-api-openapi.yml
- filename: solcast-soiling-losses-api-openapi.yml
  format: yaml
  label: Solcast Soiling Losses API
  slug: solcast-soiling-losses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-soiling-losses-api-openapi.yml
- filename: solcast-tmy-api-openapi.yml
  format: yaml
  label: Solcast TMY API
  slug: solcast-tmy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-tmy-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@solcast.com.au"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: solcast.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: solcast.com.au
  spf: true
hosts:
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: solcast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: docs.solcast.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.solcast.com.au
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Solcast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solcast, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Solcast
provider_slug: solcast
slug: solcast-domain-security
source_filename: solcast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: solcast.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.solcast.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.solcast.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: solcast.com\n  dnssec: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@solcast.com.au\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: solcast.com.au\n  dnssec: false\n  caa: []\n  spf: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solcast/security/solcast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Solar
- Energy
- Forecasting
- Irradiance
- Weather
- Renewable Energy
- PV Power
---
