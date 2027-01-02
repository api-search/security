---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: poppinshealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.poppinshealth.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Poppins Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Poppins Health, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Poppins Health
provider_slug: poppins-health
slug: poppins-health-domain-security
source_filename: poppins-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.poppinshealth.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: poppinshealth.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poppins-health/security/poppins-health-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Health Insurance
- Insurance
- Healthcare
- Small Business
- Employee Benefits
- Insurtech
---
