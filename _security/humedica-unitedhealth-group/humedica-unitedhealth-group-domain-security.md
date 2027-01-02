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
  dnssec: true
  dnssec_validated: true
  domain: humedica.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - microsoft
hosts:
- host: www.humedica.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Humedica (UnitedHealth Group) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humedica (UnitedHealth Group), probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Humedica (UnitedHealth Group)
provider_slug: humedica-unitedhealth-group
slug: humedica-unitedhealth-group-domain-security
source_filename: humedica-unitedhealth-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.humedica.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: humedica.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humedica-unitedhealth-group/security/humedica-unitedhealth-group-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Ai Apps
- Healthcare
- Health Analytics
- Clinical Data
- Optum
- UnitedHealth Group
---
