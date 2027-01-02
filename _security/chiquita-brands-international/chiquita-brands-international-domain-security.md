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
  domain: chiquita.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 15:36:36 2027 GMT
  host: www.chiquita.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chiquita Brands International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chiquita Brands International, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chiquita Brands International
provider_slug: chiquita-brands-international
slug: chiquita-brands-international-domain-security
source_filename: chiquita-brands-international-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chiquita.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:36:36 2027 GMT\n  hsts: false\ndomains:\n- domain: chiquita.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chiquita-brands-international/security/chiquita-brands-international-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agribusiness
- Bananas
- Consumer Packaged Goods
- Distribution
- Fresh Produce
- Fruit
- Global Supply Chain
- Latin America
- Plantations
- Plantains
- Pineapples
- Retail
- Sustainability
---
