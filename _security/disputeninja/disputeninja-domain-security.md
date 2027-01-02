---
api_specs:
- filename: disputeninja-disputes-api-openapi.yml
  format: yaml
  label: DisputeNinja Disputes API
  slug: disputeninja-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputeninja/openapi/disputeninja-disputes-api-openapi.yml
- filename: disputeninja-files-api-openapi.yml
  format: yaml
  label: DisputeNinja Files API
  slug: disputeninja-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputeninja/openapi/disputeninja-files-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: disputeninja.ai
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: disputeninja.io
  spf: true
hosts:
- cert_expires: Feb 10 17:26:08 2027 GMT
  host: disputeninja.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 09:03:17 2027 GMT
  host: docs.disputeninja.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 10:52:56 2027 GMT
  host: app.disputeninja.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DisputeNinja Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DisputeNinja, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DisputeNinja
provider_slug: disputeninja
slug: disputeninja-domain-security
source_filename: disputeninja-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: disputeninja.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:26:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.disputeninja.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:03:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.disputeninja.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:52:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: disputeninja.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n- domain: disputeninja.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disputeninja/security/disputeninja-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chargebacks
- Disputes
- Payments
- Fraud Prevention
- Artificial Intelligence
- Fintech
- Company
---
