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
  domain: kobo360.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.kobo360.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kobo360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kobo360, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kobo360
provider_slug: kobo360
slug: kobo360-domain-security
source_filename: kobo360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kobo360.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kobo360.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kobo360/security/kobo360-domain-security.yml
summary_line: DMARC
tags:
- Logistics
- Freight
- Trucking
- Digital Freight Marketplace
- Supply Chain
- Transportation
- B2B Marketplace
- Long Haul
- Africa
- Nigeria
- Pan-African
- Fleet Management
- Shipper Platform
- Carrier Platform
- G-LOS
- Logistics SaaS
- Freight Visibility
- Embedded Finance
---
