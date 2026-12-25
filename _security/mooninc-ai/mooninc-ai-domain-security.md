---
api_specs:
- filename: mooninc-ai-check-api-openapi.yml
  format: yaml
  label: Moon Inc. Check API
  slug: mooninc-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-check-api-openapi.yml
- filename: mooninc-ai-commerce-api-openapi.yml
  format: yaml
  label: Moon Inc. Commerce API
  slug: mooninc-ai-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-commerce-api-openapi.yml
- filename: mooninc-ai-health-api-openapi.yml
  format: yaml
  label: Moon Inc. Health API
  slug: mooninc-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-health-api-openapi.yml
- filename: mooninc-ai-names-api-openapi.yml
  format: yaml
  label: Moon Inc. Names API
  slug: mooninc-ai-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-names-api-openapi.yml
- filename: mooninc-ai-prices-api-openapi.yml
  format: yaml
  label: Moon Inc. Prices API
  slug: mooninc-ai-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-prices-api-openapi.yml
- filename: mooninc-ai-suggest-api-openapi.yml
  format: yaml
  label: Moon Inc. Suggest API
  slug: mooninc-ai-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-suggest-api-openapi.yml
- filename: mooninc-ai-tools-api-openapi.yml
  format: yaml
  label: Moon Inc. Tools API
  slug: mooninc-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mooninc.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 13:23:13 2027 GMT
  host: mooninc.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moon Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moon Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Moon Inc.
provider_slug: mooninc-ai
slug: mooninc-ai-domain-security
source_filename: mooninc-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mooninc.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mooninc.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mooninc-ai/security/mooninc-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Domains
- Domain Availability
- DNS
- MCP
- Artificial Intelligence
- Technology Studio
---
