---
api_specs:
- filename: talkie-ai-calls-api-openapi.yml
  format: yaml
  label: Talkie.ai Calls API
  slug: talkie-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkie-ai/openapi/talkie-ai-calls-api-openapi.yml
- filename: talkie-ai-contacts-api-openapi.yml
  format: yaml
  label: Talkie.ai Contacts API
  slug: talkie-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkie-ai/openapi/talkie-ai-contacts-api-openapi.yml
- filename: talkie-ai-data-collection-api-openapi.yml
  format: yaml
  label: Talkie.ai Data Collection API
  slug: talkie-ai-data-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkie-ai/openapi/talkie-ai-data-collection-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: talkie.ai
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 00:00:39 2027 GMT
  host: talkie.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: docs.talkie.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.talkie.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Talkie.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Talkie.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Talkie.ai
provider_slug: talkie-ai
slug: talkie-ai-domain-security
source_filename: talkie-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: talkie.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 00:00:39 2027 GMT\n  hsts: false\n- host: docs.talkie.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.talkie.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: talkie.ai\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/talkie-ai/security/talkie-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Healthcare
- Medical Receptionist
- HIPAA
---
