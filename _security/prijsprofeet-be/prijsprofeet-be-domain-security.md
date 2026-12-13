---
api_specs:
- filename: prijsprofeet-be-openapi.yml
  format: yaml
  label: PrijsProfeet API
  slug: prijsprofeet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-be/openapi/prijsprofeet-be-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prijsprofeet.be
  spf: true
hosts:
- cert_expires: Dec 24 03:43:17 2026 GMT
  host: prijsprofeet.be
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PrijsProfeet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrijsProfeet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PrijsProfeet
provider_slug: prijsprofeet-be
slug: prijsprofeet-be-domain-security
source_filename: prijsprofeet-be-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prijsprofeet.be\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 03:43:17 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prijsprofeet.be\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prijsprofeet-be/security/prijsprofeet-be-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Price Comparison
- Groceries
- Belgium
- Netherlands
- Germany
---
