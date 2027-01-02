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
  domain: dalrrd.gov.za
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: www.dalrrd.gov.za
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Department of Land Reform and Rural Development (DLRRD) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Department of Land Reform and Rural Development (DLRRD), probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Department of Land Reform and Rural Development (DLRRD)
provider_slug: department-of-land-reform-and-rural-development-dlrrd
slug: department-of-land-reform-and-rural-development-dlrrd-domain-security
source_filename: department-of-land-reform-and-rural-development-dlrrd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dalrrd.gov.za\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dalrrd.gov.za\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/department-of-land-reform-and-rural-development-dlrrd/security/department-of-land-reform-and-rural-development-dlrrd-domain-security.yml
summary_line: DMARC
tags:
- Government
- South Africa
- Land Reform
- Rural Development
- Public Services
- Company
---
