---
api_specs:
- filename: xemelgo-asset-api-openapi.yml
  format: yaml
  label: Xemelgo Asset API
  slug: xemelgo-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-asset-api-openapi.yml
- filename: xemelgo-inventory-api-openapi.yml
  format: yaml
  label: Xemelgo Inventory API
  slug: xemelgo-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-inventory-api-openapi.yml
- filename: xemelgo-package-api-openapi.yml
  format: yaml
  label: Xemelgo Package API
  slug: xemelgo-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-package-api-openapi.yml
- filename: xemelgo-workorder-api-openapi.yml
  format: yaml
  label: Xemelgo Workorder API
  slug: xemelgo-workorder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-workorder-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xemelgo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  2 21:24:03 2027 GMT
  host: xemelgo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xemelgo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xemelgo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xemelgo
provider_slug: xemelgo
slug: xemelgo-domain-security
source_filename: xemelgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xemelgo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:24:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xemelgo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xemelgo/security/xemelgo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- RFID
- Supply Chain
- Manufacturing
- Inventory
- Asset Tracking
- IoT
- GraphQL
- Webhook
---
