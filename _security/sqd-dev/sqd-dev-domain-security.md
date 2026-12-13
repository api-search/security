---
api_specs:
- filename: sqd-dev-datasets-api-openapi.yml
  format: yaml
  label: SQD Datasets API
  slug: sqd-dev-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sqd-dev/openapi/sqd-dev-datasets-api-openapi.yml
- filename: sqd-dev-streaming-api-openapi.yml
  format: yaml
  label: SQD Streaming API
  slug: sqd-dev-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sqd-dev/openapi/sqd-dev-streaming-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sqd.dev
  spf: true
hosts:
- cert_expires: Feb  4 19:32:08 2027 GMT
  host: sqd.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SQD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SQD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SQD
provider_slug: sqd-dev
slug: sqd-dev-domain-security
source_filename: sqd-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sqd.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 19:32:08 2027 GMT\n  hsts: false\ndomains:\n- domain: sqd.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sqd-dev/security/sqd-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- Data
- Onchain
- Developers
---
