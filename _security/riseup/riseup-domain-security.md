---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:hostmaster@riseup.net"
  dmarc: false
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: riseup.net
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 20:30:22 2027 GMT
  host: www.riseup.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Riseup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Riseup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Riseup
provider_slug: riseup
slug: riseup-domain-security
source_filename: riseup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.riseup.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:30:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: riseup.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:hostmaster@riseup.net\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/riseup/security/riseup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Activism
- Privacy
- Secure Communication
- Open Source
- Non-Profit
---
