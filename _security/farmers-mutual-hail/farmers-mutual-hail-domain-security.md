---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 iodef "\"mailto:caa@fmh.com\""
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fmh.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 15 23:59:59 2027 GMT
  host: www.fmh.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Farmers Mutual Hail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmers Mutual Hail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Farmers Mutual Hail
provider_slug: farmers-mutual-hail
slug: farmers-mutual-hail-domain-security
source_filename: farmers-mutual-hail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fmh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fmh.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"\\\"mailto:caa@fmh.com\\\"\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmers-mutual-hail/security/farmers-mutual-hail-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Insurance
- Agriculture
- Hail
- Crop
- United States
---
