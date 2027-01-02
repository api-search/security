---
api_specs:
- filename: ninetailed-events-api-openapi.yml
  format: yaml
  label: Ninetailed Events API
  slug: ninetailed-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetailed/openapi/ninetailed-events-api-openapi.yml
- filename: ninetailed-profiles-api-openapi.yml
  format: yaml
  label: Ninetailed Profiles API
  slug: ninetailed-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninetailed/openapi/ninetailed-profiles-api-openapi.yml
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
  domain: contentful.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - miro
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ninetailed.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 08:50:37 2027 GMT
  host: www.contentful.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 04:12:44 2027 GMT
  host: experience.ninetailed.co
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ninetailed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ninetailed, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ninetailed
provider_slug: ninetailed
slug: ninetailed-domain-security
source_filename: ninetailed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.contentful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:50:37 2027 GMT\n  hsts: null\n- host: experience.ninetailed.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:12:44 2027 GMT\n  hsts: null\ndomains:\n- domain: contentful.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ ninetailed.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ninetailed/security/ninetailed-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Personalization
- Experimentation
- A/B Testing
- Audience Segmentation
- Feature Flags
- Edge Computing
- Content Management
---
