---
api_specs:
- filename: cometmessenger-delivery-book-api-openapi.yml
  format: yaml
  label: Comet Messenger Service Book API
  slug: cometmessenger-delivery-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometmessenger-delivery/openapi/cometmessenger-delivery-book-api-openapi.yml
- filename: cometmessenger-delivery-orders-api-openapi.yml
  format: yaml
  label: Comet Messenger Service Orders API
  slug: cometmessenger-delivery-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometmessenger-delivery/openapi/cometmessenger-delivery-orders-api-openapi.yml
- filename: cometmessenger-delivery-quote-api-openapi.yml
  format: yaml
  label: Comet Messenger Service Quote API
  slug: cometmessenger-delivery-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometmessenger-delivery/openapi/cometmessenger-delivery-quote-api-openapi.yml
- filename: cometmessenger-delivery-status-api-openapi.yml
  format: yaml
  label: Comet Messenger Service Status API
  slug: cometmessenger-delivery-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometmessenger-delivery/openapi/cometmessenger-delivery-status-api-openapi.yml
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
  domain: cometmessenger.delivery
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 16:43:34 2027 GMT
  host: cometmessenger.delivery
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 08:05:39 2027 GMT
  host: agents.cometmessenger.delivery
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Comet Messenger Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comet Messenger Service, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Comet Messenger Service
provider_slug: cometmessenger-delivery
slug: cometmessenger-delivery-domain-security
source_filename: cometmessenger-delivery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cometmessenger.delivery\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:43:34 2027 GMT\n  hsts: false\n- host: agents.cometmessenger.delivery\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:05:39 2027 GMT\n  hsts: null\ndomains:\n- domain: cometmessenger.delivery\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cometmessenger-delivery/security/cometmessenger-delivery-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Couriers
- Same-Day Delivery
- Logistics
- Chicago
- Delivery
- MCP
---
