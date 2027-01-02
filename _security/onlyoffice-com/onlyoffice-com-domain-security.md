---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onlyoffice.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: May  9 17:01:59 2027 GMT
  host: onlyoffice.com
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
name: ONLYOFFICE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ONLYOFFICE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ONLYOFFICE
provider_slug: onlyoffice-com
slug: onlyoffice-com-domain-security
source_filename: onlyoffice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onlyoffice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 17:01:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: onlyoffice.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onlyoffice-com/security/onlyoffice-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Office Suite
- Collaboration
- Artificial Intelligence
- Document Editing
---
