---
api_specs:
- filename: xoserve-shipper-api-openapi.yml
  format: yaml
  label: Xoserve Shipper API
  slug: xoserve-shipper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xoserve/openapi/xoserve-shipper-api-openapi.yml
- filename: xoserve-supplier-api-openapi.yml
  format: yaml
  label: Xoserve Supplier API
  slug: xoserve-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xoserve/openapi/xoserve-supplier-api-openapi.yml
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
  domain: xoserve.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: correla.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - notion
  - openai
hosts:
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: www.xoserve.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 15:31:53 2027 GMT
  host: discoveryapiportal.correla.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  5 15:32:17 2027 GMT
  host: www.findmysupplier.energy
  hsts: true
  hsts_max_age: 7776000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xoserve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xoserve, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xoserve
provider_slug: xoserve
slug: xoserve-domain-security
source_filename: xoserve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xoserve.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: discoveryapiportal.correla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 15:31:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.findmysupplier.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 15:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\ndomains:\n- domain: xoserve.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n- domain: correla.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xoserve/security/xoserve-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United Kingdom
- Gas
- Utilities
- Energy Markets
- Meter Data
- Gas Networks
- Central Data Service Provider
- Data Services
---
