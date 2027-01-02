---
api_specs:
- filename: stelardigital-com-ai-api-openapi.yml
  format: yaml
  label: Stelar Digital AI API
  slug: stelardigital-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stelardigital-com/openapi/stelardigital-com-ai-api-openapi.yml
- filename: stelardigital-com-crypto-api-openapi.yml
  format: yaml
  label: Stelar Digital Crypto API
  slug: stelardigital-com-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stelardigital-com/openapi/stelardigital-com-crypto-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stelardigital.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Jan 20 01:48:04 2027 GMT
  host: stelardigital.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 01:48:04 2027 GMT
  host: api.stelardigital.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stelar Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stelar Digital, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stelar Digital
provider_slug: stelardigital-com
slug: stelardigital-com-domain-security
source_filename: stelardigital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stelardigital.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:48:04 2027 GMT\n  hsts: false\n- host: api.stelardigital.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:48:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stelardigital.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stelardigital-com/security/stelardigital-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Shopify
- Automation
- Video
- Development
---
