---
api_specs:
- filename: sayari-openapi-generated.yml
  format: yaml
  label: Sayari API
  slug: sayari-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sayari/openapi/_ae-authored/sayari-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sayari.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb  8 11:54:55 2027 GMT
  host: sayari.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sayari Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sayari, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sayari
provider_slug: sayari
slug: sayari-domain-security
source_filename: sayari-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sayari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:54:55 2027 GMT\n  hsts: false\ndomains:\n- domain: sayari.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sayari/security/sayari-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Risk Intelligence
- Compliance
- Sanctions Screening
- Beneficial Ownership
- Trade Compliance
- Economic Security
- Artificial Intelligence
- Third-Party Risk Management
---
