---
api_specs:
- filename: rampify-dev-action-items-api-openapi.yml
  format: yaml
  label: Rampify Action Items API
  slug: rampify-dev-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rampify-dev/openapi/rampify-dev-action-items-api-openapi.yml
- filename: rampify-dev-clients-api-openapi.yml
  format: yaml
  label: Rampify Clients API
  slug: rampify-dev-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rampify-dev/openapi/rampify-dev-clients-api-openapi.yml
- filename: rampify-dev-sites-api-openapi.yml
  format: yaml
  label: Rampify Sites API
  slug: rampify-dev-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rampify-dev/openapi/rampify-dev-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rampify.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 04:19:58 2027 GMT
  host: rampify.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:21:43 2027 GMT
  host: www.rampify.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rampify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rampify, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rampify
provider_slug: rampify-dev
slug: rampify-dev-domain-security
source_filename: rampify-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rampify.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:19:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.rampify.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:21:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rampify.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rampify-dev/security/rampify-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- SEO
- Developer Tools
- Marketing
- Automation
---
