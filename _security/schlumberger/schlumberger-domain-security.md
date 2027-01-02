---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:pki-admin-manager@slb.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slb.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.slb.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 13:28:54 2027 GMT
  host: developer.slb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: api.slb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SLB (Schlumberger) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SLB (Schlumberger), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SLB (Schlumberger)
provider_slug: schlumberger
slug: schlumberger-domain-security
source_filename: schlumberger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.slb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.slb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 13:28:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.slb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: slb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:pki-admin-manager@slb.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n \
  \ - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schlumberger/security/schlumberger-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Oilfield Services
- Oil and Gas
---
