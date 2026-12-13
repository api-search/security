---
api_specs:
- filename: workmagic-io-enrich-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Enrich Orders API
  slug: workmagic-io-enrich-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-enrich-orders-api-openapi.yml
- filename: workmagic-io-extras-api-openapi.yml
  format: yaml
  label: WorkMagic Extras API
  slug: workmagic-io-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-extras-api-openapi.yml
- filename: workmagic-io-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Orders API
  slug: workmagic-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-orders-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: workmagic.io
  spf: true
hosts:
- cert_expires: Feb 25 04:18:50 2027 GMT
  host: workmagic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WorkMagic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WorkMagic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WorkMagic
provider_slug: workmagic-io
slug: workmagic-io-domain-security
source_filename: workmagic-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workmagic.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workmagic.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workmagic-io/security/workmagic-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Incrementality
- Attribution
- Media Mix Modeling
- Marketing Analytics
---
