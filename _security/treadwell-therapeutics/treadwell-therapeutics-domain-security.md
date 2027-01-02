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
  dnssec_validated: true
  domain: treadwelltx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 22:50:11 2027 GMT
  host: treadwelltx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Treadwell Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Treadwell Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Treadwell Therapeutics
provider_slug: treadwell-therapeutics
slug: treadwell-therapeutics-domain-security
source_filename: treadwell-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: treadwelltx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:50:11 2027 GMT\n  hsts: false\ndomains:\n- domain: treadwelltx.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/treadwell-therapeutics/security/treadwell-therapeutics-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Biotechnology
- Pharmaceuticals
- Oncology
- Life Sciences
- Healthcare
- Clinical Trials
- Drug Discovery
---
