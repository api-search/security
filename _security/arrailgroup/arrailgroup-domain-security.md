---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arrailgroup.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 12 16:58:04 2027 GMT
  host: www.arrailgroup.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Arrail Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arrail Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Arrail Group
provider_slug: arrailgroup
slug: arrailgroup-domain-security
source_filename: arrailgroup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arrailgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 16:58:04 2027 GMT\n  hsts: false\ndomains:\n- domain: arrailgroup.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arrailgroup/security/arrailgroup-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Dental
- Healthcare
- Dental Services
- China
- Qiming Portfolio
---
