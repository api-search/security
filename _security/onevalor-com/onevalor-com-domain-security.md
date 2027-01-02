---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@onevalor.com"
  - 0 issue "ssl.com"
  - 0 issuewild "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onevalor.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
hosts:
- cert_expires: Mar  8 09:06:16 2027 GMT
  host: onevalor.com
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
name: Valor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Valor
provider_slug: onevalor-com
slug: onevalor-com-domain-security
source_filename: onevalor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onevalor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 09:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: onevalor.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@onevalor.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onevalor-com/security/onevalor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Oil and Gas
- Mineral Management
- Financial Services
- Consulting
- Technology
---
