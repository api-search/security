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
  domain: ourbranch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar  3 14:05:28 2027 GMT
  host: www.ourbranch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: docs.v2.api.ourbranch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 21:21:50 2027 GMT
  host: api.ourbranch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Branch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Branch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Branch
provider_slug: branch-insurance
slug: branch-insurance-domain-security
source_filename: branch-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ourbranch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 14:05:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.v2.api.ourbranch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: false\n- host: api.ourbranch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:21:50 2027 GMT\n  hsts: false\ndomains:\n- domain: ourbranch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/branch-insurance/security/branch-insurance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Home Insurance
- Auto Insurance
- Umbrella Insurance
- Bundled Insurance
- Insurtech
- Reciprocal Exchange
- Embedded Insurance
- Quote to Bind
- GraphQL
- Partner API
- Affinity
- Mortgage
- Columbus Ohio
- Renters Insurance
---
