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
  dnssec: true
  dnssec_validated: false
  domain: folkhalsomyndigheten.se
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: Mar 13 08:43:43 2027 GMT
  host: www.folkhalsomyndigheten.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: portal.folkhalsomyndigheten.se
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Folkhalsomyndigheten (Public Health Agency of Sweden) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Folkhalsomyndigheten (Public Health Agency of Sweden), probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Folkhalsomyndigheten (Public Health Agency of Sweden)
provider_slug: folkhalsomyndigheten
slug: folkhalsomyndigheten-domain-security
source_filename: folkhalsomyndigheten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.folkhalsomyndigheten.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:43:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.folkhalsomyndigheten.se\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: folkhalsomyndigheten.se\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/folkhalsomyndigheten/security/folkhalsomyndigheten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Public Health
- Sweden
- Data
---
