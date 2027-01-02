---
api_specs:
- filename: saax-protocol-com-health-api-openapi.yml
  format: yaml
  label: SAAX Protocol Health API
  slug: saax-protocol-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saax-protocol-com/openapi/saax-protocol-com-health-api-openapi.yml
- filename: saax-protocol-com-receipt-api-openapi.yml
  format: yaml
  label: SAAX Protocol Receipt API
  slug: saax-protocol-com-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saax-protocol-com/openapi/saax-protocol-com-receipt-api-openapi.yml
- filename: saax-protocol-com-route-api-openapi.yml
  format: yaml
  label: SAAX Protocol Route API
  slug: saax-protocol-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saax-protocol-com/openapi/saax-protocol-com-route-api-openapi.yml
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
  domain: saax-protocol.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 20:29:54 2027 GMT
  host: saax-protocol.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SAAX Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAAX Protocol, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SAAX Protocol
provider_slug: saax-protocol-com
slug: saax-protocol-com-domain-security
source_filename: saax-protocol-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saax-protocol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:29:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: saax-protocol.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saax-protocol-com/security/saax-protocol-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Protocol
- Finance
- Decentralized
- Smart Contracts
---
