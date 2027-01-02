---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: sqzbiotech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
hosts:
- host: sqzbiotech.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SQZ Biotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SQZ Biotech, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SQZ Biotech
provider_slug: sqz-biotech
slug: sqz-biotech-domain-security
source_filename: sqz-biotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sqzbiotech.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sqzbiotech.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sqz-biotech/security/sqz-biotech-domain-security.yml
summary_line: DMARC
tags:
- Company
- Life Sciences
- Biotechnology
- Cell Therapy
- Immunotherapy
- Healthcare
---
