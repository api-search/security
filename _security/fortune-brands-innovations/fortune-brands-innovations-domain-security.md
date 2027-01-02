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
  domain: fbin.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - twilio
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: www.fbin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: developer.fbin.com
  https: false
  https_record:
    present: false
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: api.fbin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fortune Brands Innovations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fortune Brands Innovations, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fortune Brands Innovations
provider_slug: fortune-brands-innovations
slug: fortune-brands-innovations-domain-security
source_filename: fortune-brands-innovations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fbin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\n- host: developer.fbin.com\n  https_record:\n    present: false\n  https: false\n- host: api.fbin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fbin.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fortune-brands-innovations/security/fortune-brands-innovations-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Home Products
- Hardware
- Security
- Fortune 1000
---
