---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Pandora GraphQL API
  slug: pandora-graphql-api
  spec_type: OpenAPI
  url: https://developer.pandora.com/docs/reference/graphql/
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pandora.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
  - webex
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.pandora.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: developer.pandora.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: ce.pandora.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pandora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pandora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pandora
provider_slug: pandora
slug: pandora-domain-security
source_filename: pandora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pandora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.pandora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: false\n- host: ce.pandora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: pandora.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pandora/security/pandora-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Music
- Streaming
- Radio
- Podcasts
- Music Genome Project
- Personalization
- Audio
---
