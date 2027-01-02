---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: theguarantors.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - notion
  - openai
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb 23 12:18:33 2027 GMT
  host: www.theguarantors.com
  hsts: true
  hsts_max_age: 1800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 13:51:04 2027 GMT
  host: docs.theguarantors.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  9 16:05:52 2027 GMT
  host: api.theguarantors.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TheGuarantors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheGuarantors, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TheGuarantors
provider_slug: theguarantors
slug: theguarantors-domain-security
source_filename: theguarantors-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.theguarantors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:18:33 2027 GMT\n  hsts: true\n  hsts_max_age: 1800\n- host: docs.theguarantors.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 13:51:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.theguarantors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  9 16:05:52 2027 GMT\n  hsts: null\ndomains:\n- domain: theguarantors.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - notion\n  - openai\n  - slack\n\
  \  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theguarantors/security/theguarantors-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Fintech
- Insurance
- Real Estate
- Rentals
- PropTech
- Lease Guarantee
- Renters Insurance
---
