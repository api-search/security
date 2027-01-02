---
api_specs:
- filename: vruum-ai-analytics-api-openapi.yml
  format: yaml
  label: Vruum Analytics API
  slug: vruum-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-analytics-api-openapi.yml
- filename: vruum-ai-deals-api-openapi.yml
  format: yaml
  label: Vruum Deals API
  slug: vruum-ai-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-deals-api-openapi.yml
- filename: vruum-ai-facade-api-openapi.yml
  format: yaml
  label: Vruum Facade API
  slug: vruum-ai-facade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-facade-api-openapi.yml
- filename: vruum-ai-intelligence-api-openapi.yml
  format: yaml
  label: Vruum Intelligence API
  slug: vruum-ai-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-intelligence-api-openapi.yml
- filename: vruum-ai-marketing-api-openapi.yml
  format: yaml
  label: Vruum Marketing API
  slug: vruum-ai-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-marketing-api-openapi.yml
- filename: vruum-ai-network-api-openapi.yml
  format: yaml
  label: Vruum Network API
  slug: vruum-ai-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-network-api-openapi.yml
- filename: vruum-ai-outreach-api-openapi.yml
  format: yaml
  label: Vruum Outreach API
  slug: vruum-ai-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-outreach-api-openapi.yml
- filename: vruum-ai-people-api-openapi.yml
  format: yaml
  label: Vruum People API
  slug: vruum-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-people-api-openapi.yml
- filename: vruum-ai-tasks-api-openapi.yml
  format: yaml
  label: Vruum Tasks API
  slug: vruum-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vruum.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  8 02:19:17 2027 GMT
  host: vruum.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 14:31:43 2027 GMT
  host: api.vruum.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vruum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vruum, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vruum
provider_slug: vruum-ai
slug: vruum-ai-domain-security
source_filename: vruum-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vruum.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:19:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vruum.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:31:43 2027 GMT\n  hsts: null\ndomains:\n- domain: vruum.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vruum-ai/security/vruum-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sales
- Marketing
- B2B
- Revenue
---
