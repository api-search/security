---
api_specs:
- filename: 0si-ai-companies-api-openapi.yml
  format: yaml
  label: 공시.ai Companies API
  slug: 0si-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-companies-api-openapi.yml
- filename: 0si-ai-disclosures-api-openapi.yml
  format: yaml
  label: 공시.ai Disclosures API
  slug: 0si-ai-disclosures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-disclosures-api-openapi.yml
- filename: 0si-ai-sec-api-openapi.yml
  format: yaml
  label: 공시.ai Sec API
  slug: 0si-ai-sec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-sec-api-openapi.yml
- filename: 0si-ai-status-api-openapi.yml
  format: yaml
  label: 공시.ai Status API
  slug: 0si-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-status-api-openapi.yml
- filename: 0si-ai-stream-api-openapi.yml
  format: yaml
  label: 공시.ai Stream API
  slug: 0si-ai-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-stream-api-openapi.yml
- filename: 0si-ai-usage-api-openapi.yml
  format: yaml
  label: 공시.ai Usage API
  slug: 0si-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-usage-api-openapi.yml
- filename: 0si-ai-webhooks-api-openapi.yml
  format: yaml
  label: 공시.ai Webhooks API
  slug: 0si-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0si-ai/openapi/0si-ai-webhooks-api-openapi.yml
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
  domain: 0si.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 10:36:06 2027 GMT
  host: 0si.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 10:36:06 2027 GMT
  host: app.0si.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 공시.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 공시.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 공시.ai
provider_slug: 0si-ai
slug: 0si-ai-domain-security
source_filename: 0si-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 0si.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:36:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.0si.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:36:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 0si.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/0si-ai/security/0si-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Finance
- Filings
- South Korea
- USA
---
