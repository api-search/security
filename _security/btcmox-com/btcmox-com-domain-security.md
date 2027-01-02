---
api_specs:
- filename: btcmox-com-bitcoin-fee-api-openapi.yml
  format: yaml
  label: BTCMox Bitcoin Fee API
  slug: btcmox-com-bitcoin-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-bitcoin-fee-api-openapi.yml
- filename: btcmox-com-catalog-api-openapi.yml
  format: yaml
  label: BTCMox Catalog API
  slug: btcmox-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-catalog-api-openapi.yml
- filename: btcmox-com-health-api-openapi.yml
  format: yaml
  label: BTCMox Health API
  slug: btcmox-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-health-api-openapi.yml
- filename: btcmox-com-page-api-openapi.yml
  format: yaml
  label: BTCMox Page API
  slug: btcmox-com-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-page-api-openapi.yml
- filename: btcmox-com-rates-api-openapi.yml
  format: yaml
  label: BTCMox Rates API
  slug: btcmox-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-rates-api-openapi.yml
- filename: btcmox-com-tools-api-openapi.yml
  format: yaml
  label: BTCMox Tools API
  slug: btcmox-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: btcmox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 15:45:36 2027 GMT
  host: www.btcmox.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BTCMox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BTCMox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: BTCMox
provider_slug: btcmox-com
slug: btcmox-com-domain-security
source_filename: btcmox-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.btcmox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 15:45:36 2027 GMT\n  hsts: false\ndomains:\n- domain: btcmox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/btcmox-com/security/btcmox-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Research
- Tools
---
