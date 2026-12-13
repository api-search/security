---
api_specs:
- filename: arlula-archive-api-openapi.yml
  format: yaml
  label: Arlula Archive API
  slug: arlula-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlula/openapi/arlula-archive-api-openapi.yml
- filename: arlula-connection-api-openapi.yml
  format: yaml
  label: Arlula Connection API
  slug: arlula-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlula/openapi/arlula-connection-api-openapi.yml
- filename: arlula-orders-api-openapi.yml
  format: yaml
  label: Arlula Orders API
  slug: arlula-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlula/openapi/arlula-orders-api-openapi.yml
- filename: arlula-tasking-api-openapi.yml
  format: yaml
  label: Arlula Tasking API
  slug: arlula-tasking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlula/openapi/arlula-tasking-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: arlula.com
  spf: true
hosts:
- cert_expires: Jan 25 07:25:47 2027 GMT
  host: arlula.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 20:54:08 2027 GMT
  host: dashboard.arlula.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 20:54:18 2027 GMT
  host: api.arlula.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arlula Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arlula, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Arlula
provider_slug: arlula
slug: arlula-domain-security
source_filename: arlula-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arlula.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:25:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dashboard.arlula.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:54:08 2027 GMT\n  hsts: null\n- host: api.arlula.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:54:18 2027 GMT\n  hsts: null\ndomains:\n- domain: arlula.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arlula/security/arlula-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Earth Observation
- Geospatial
- Imagery
- Remote Sensing
- Satellite
---
