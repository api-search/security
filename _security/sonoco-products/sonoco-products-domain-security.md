---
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
  domain: sonoco.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: true
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: www.sonoco.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sonoco Products Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonoco Products, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sonoco Products
provider_slug: sonoco-products
slug: sonoco-products-domain-security
source_filename: sonoco-products-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sonoco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sonoco.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sonoco-products/security/sonoco-products-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Packaging
- Manufacturing
- Consumer Goods
- Industrial
- Sustainability
- Fortune 500
---
