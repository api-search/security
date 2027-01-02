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
  dnssec_validated: true
  domain: ehalsomyndigheten.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - microsoft
hosts:
- cert_expires: Feb 22 20:25:22 2027 GMT
  host: www.ehalsomyndigheten.se
  hsts: true
  hsts_max_age: 11664000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: portal.ehalsomyndigheten.se
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: E-halsomyndigheten (Swedish eHealth Agency) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for E-halsomyndigheten (Swedish eHealth Agency), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: E-halsomyndigheten (Swedish eHealth Agency)
provider_slug: ehalsomyndigheten
slug: ehalsomyndigheten-domain-security
source_filename: ehalsomyndigheten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ehalsomyndigheten.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:25:22 2027 GMT\n  hsts: true\n  hsts_max_age: 11664000\n- host: portal.ehalsomyndigheten.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ehalsomyndigheten.se\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ehalsomyndigheten/security/ehalsomyndigheten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Health
- Sweden
- Government
- Digital Health
---
