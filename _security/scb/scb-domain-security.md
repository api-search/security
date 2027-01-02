---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "expisoft.se"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:hostmaster@scb.se"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: scb.se
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 16 14:13:25 2027 GMT
  host: scb.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SCB Statistics Sweden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SCB Statistics Sweden, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SCB Statistics Sweden
provider_slug: scb
slug: scb-domain-security
source_filename: scb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scb.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 14:13:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scb.se\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"expisoft.se\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:hostmaster@scb.se\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scb/security/scb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Statistics
- Sweden
- Government
- Data
---
