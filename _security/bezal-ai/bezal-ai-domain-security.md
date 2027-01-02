---
api_specs:
- filename: bezal-ai-businesses-api-openapi.yml
  format: yaml
  label: Bezal Businesses API
  slug: bezal-ai-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezal-ai/openapi/bezal-ai-businesses-api-openapi.yml
- filename: bezal-ai-categories-api-openapi.yml
  format: yaml
  label: Bezal Categories API
  slug: bezal-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezal-ai/openapi/bezal-ai-categories-api-openapi.yml
- filename: bezal-ai-health-api-openapi.yml
  format: yaml
  label: Bezal Health API
  slug: bezal-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezal-ai/openapi/bezal-ai-health-api-openapi.yml
- filename: bezal-ai-requests-api-openapi.yml
  format: yaml
  label: Bezal Requests API
  slug: bezal-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezal-ai/openapi/bezal-ai-requests-api-openapi.yml
- filename: bezal-ai-open-api-api-openapi.yml
  format: yaml
  label: Bezal Open API
  slug: bezal-ai-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezal-ai/openapi/bezal-ai-open-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bezal.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 19:21:04 2027 GMT
  host: bezal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bezal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bezal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Bezal
provider_slug: bezal-ai
slug: bezal-ai-domain-security
source_filename: bezal-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bezal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 19:21:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bezal.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bezal-ai/security/bezal-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Software-as-a-Service
- Local Business
- Lead Generation
- Automation
---
