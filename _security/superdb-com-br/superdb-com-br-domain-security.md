---
api_specs:
- filename: superdb-com-br-openapi-generated.yml
  format: yaml
  label: SuperDB API
  slug: superdb-com-br-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdb-com-br/openapi/_ae-authored/superdb-com-br-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: superdb.com.br
  spf: true
hosts:
- cert_expires: Jan 17 19:21:47 2027 GMT
  host: superdb.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuperDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SuperDB
provider_slug: superdb-com-br
slug: superdb-com-br-domain-security
source_filename: superdb-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superdb.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:21:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: superdb.com.br\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superdb-com-br/security/superdb-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Backend-as-a-Service
- Brazil
- PostgreSQL
- Authentication
- Real-Time
---
