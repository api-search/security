---
api_specs:
- filename: hugedomains-public-catalog-api-openapi.yml
  format: yaml
  label: HugeDomains Public Catalog API
  slug: hugedomains-public-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hugedomains/openapi/hugedomains-public-catalog-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: api.hugedomains.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: hugedomains.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 15:36:11 2027 GMT
  host: www.hugedomains.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 15:36:11 2027 GMT
  host: api.hugedomains.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HugeDomains Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HugeDomains, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HugeDomains
provider_slug: hugedomains
slug: hugedomains-domain-security
source_filename: hugedomains-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hugedomains.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:36:11 2027 GMT\n  hsts: false\n- host: api.hugedomains.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:36:11 2027 GMT\n  hsts: false\ndomains:\n- domain: hugedomains.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: api.hugedomains.com\n      alpn:\n      - h2\n    agents:\
  \ []\n"
source_yaml_url: https://artifacts.apis.io/hugedomains/security/hugedomains-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Domain
- Marketplace
- E-Commerce
- DNS
- Branding
---
