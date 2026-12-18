---
api_specs:
- filename: hybrd-content-api-openapi.yml
  format: yaml
  label: HYBRD Content API
  slug: hybrd-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybrd/openapi/hybrd-content-api-openapi.yml
- filename: hybrd-discovery-api-openapi.yml
  format: yaml
  label: HYBRD Discovery API
  slug: hybrd-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybrd/openapi/hybrd-discovery-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hybrd.com
  spf: true
hosts:
- cert_expires: Jan 27 18:48:07 2027 GMT
  host: www.hybrd.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HYBRD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HYBRD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HYBRD
provider_slug: hybrd
slug: hybrd-domain-security
source_filename: hybrd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hybrd.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:48:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hybrd.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hybrd/security/hybrd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fitness
- AI Coaching
- Training Plans
- Wearables
- Model Context Protocol
- Health
- Consumer
---
