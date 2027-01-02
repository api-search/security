---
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
  domain: sellerx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
  - twilio
hosts:
- cert_expires: Jun  5 07:41:03 2027 GMT
  host: www.sellerx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: mcp.sellerx.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SellerX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SellerX, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SellerX
provider_slug: sellerx
slug: sellerx-domain-security
source_filename: sellerx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sellerx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 07:41:03 2027 GMT\n  hsts: false\n- host: mcp.sellerx.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sellerx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sellerx/security/sellerx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Consumer Brand
- Retail
- Amazon Aggregator
- Marketplace-Seller
- Consumer Packaged Goods
- Germany
---
