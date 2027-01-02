---
api_specs:
- filename: packback-openapi.yml
  format: yaml
  label: Packback Questions / Discussions
  slug: questions-discussions
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packback/openapi/_original/packback-openapi.yml
- filename: packback-openapi.yml
  format: yaml
  label: Packback Writing / Deep Dives
  slug: writing-deep-dives
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packback/openapi/_original/packback-openapi.yml
- filename: packback-openapi.yml
  format: yaml
  label: Packback LTI Integration
  slug: lti-integration
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packback/openapi/_original/packback-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: packback.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  6 02:21:54 2027 GMT
  host: packback.co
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
name: Packback Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Packback, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Packback
provider_slug: packback
slug: packback-domain-security
source_filename: packback-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: packback.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:21:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: packback.co\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/packback/security/packback-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- EdTech
- Artificial Intelligence
- Discussions
- Writing Feedback
- LTI
- LMS
---
