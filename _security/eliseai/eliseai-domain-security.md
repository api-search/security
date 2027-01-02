---
api_specs:
- filename: eliseai-maintenance-api-openapi.yml
  format: yaml
  label: EliseAI Maintenance API
  slug: eliseai-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-maintenance-api-openapi.yml
- filename: eliseai-properties-v2-api-openapi.yml
  format: yaml
  label: EliseAI Properties v2 API
  slug: eliseai-properties-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-properties-v2-api-openapi.yml
- filename: eliseai-property-api-openapi.yml
  format: yaml
  label: EliseAI Property API
  slug: eliseai-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-property-api-openapi.yml
- filename: eliseai-prospect-api-openapi.yml
  format: yaml
  label: EliseAI Prospect API
  slug: eliseai-prospect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-prospect-api-openapi.yml
- filename: eliseai-support-api-openapi.yml
  format: yaml
  label: EliseAI Support API
  slug: eliseai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-support-api-openapi.yml
- filename: eliseai-units-v2-api-openapi.yml
  format: yaml
  label: EliseAI Units v2 API
  slug: eliseai-units-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-units-v2-api-openapi.yml
- filename: eliseai-workflows-api-openapi.yml
  format: yaml
  label: EliseAI Workflows API
  slug: eliseai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-workflows-api-openapi.yml
- filename: eliseai-calendar-api-openapi.yml
  format: yaml
  label: EliseAI Calendar API
  slug: eliseai-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-calendar-api-openapi.yml
- filename: eliseai-identity-verification-api-openapi.yml
  format: yaml
  label: EliseAI Identity Verification API
  slug: eliseai-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-identity-verification-api-openapi.yml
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
  domain: eliseai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meetelise.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 13 03:26:22 2027 GMT
  host: eliseai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 20:47:55 2027 GMT
  host: support.meetelise.com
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
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: api.eliseai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EliseAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EliseAI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EliseAI
provider_slug: eliseai
slug: eliseai-domain-security
source_filename: eliseai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eliseai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:26:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.meetelise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 20:47:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.eliseai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: eliseai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: meetelise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eliseai/security/eliseai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Property Management
- Real Estate
- Healthcare
- Leasing
- Voice AI
- Automation
- CRM
---
