---
api_specs:
- filename: adadiamonds-com-agentic-checkout-acp-api-openapi.yml
  format: yaml
  label: Ada Diamonds Agentic checkout (ACP) API
  slug: adadiamonds-com-agentic-checkout-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-agentic-checkout-acp-api-openapi.yml
- filename: adadiamonds-com-agentic-checkout-hosted-link-api-openapi.yml
  format: yaml
  label: Ada Diamonds Agentic checkout (hosted link) API
  slug: adadiamonds-com-agentic-checkout-hosted-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-agentic-checkout-hosted-link-api-openapi.yml
- filename: adadiamonds-com-agentic-checkout-ucp-api-openapi.yml
  format: yaml
  label: Ada Diamonds Agentic checkout (UCP) API
  slug: adadiamonds-com-agentic-checkout-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-agentic-checkout-ucp-api-openapi.yml
- filename: adadiamonds-com-agentic-commerce-discovery-api-openapi.yml
  format: yaml
  label: Ada Diamonds Agentic commerce discovery API
  slug: adadiamonds-com-agentic-commerce-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-agentic-commerce-discovery-api-openapi.yml
- filename: adadiamonds-com-appointments-api-openapi.yml
  format: yaml
  label: Ada Diamonds Appointments API
  slug: adadiamonds-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-appointments-api-openapi.yml
- filename: adadiamonds-com-bulk-api-openapi.yml
  format: yaml
  label: Ada Diamonds Bulk API
  slug: adadiamonds-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-bulk-api-openapi.yml
- filename: adadiamonds-com-catalog-api-openapi.yml
  format: yaml
  label: Ada Diamonds Catalog API
  slug: adadiamonds-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-catalog-api-openapi.yml
- filename: adadiamonds-com-content-api-openapi.yml
  format: yaml
  label: Ada Diamonds Content API
  slug: adadiamonds-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-content-api-openapi.yml
- filename: adadiamonds-com-discovery-api-openapi.yml
  format: yaml
  label: Ada Diamonds Discovery API
  slug: adadiamonds-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-discovery-api-openapi.yml
- filename: adadiamonds-com-mcp-api-openapi.yml
  format: yaml
  label: Ada Diamonds MCP API
  slug: adadiamonds-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-mcp-api-openapi.yml
- filename: adadiamonds-com-onboarding-api-openapi.yml
  format: yaml
  label: Ada Diamonds Onboarding API
  slug: adadiamonds-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-onboarding-api-openapi.yml
- filename: adadiamonds-com-search-api-openapi.yml
  format: yaml
  label: Ada Diamonds Search API
  slug: adadiamonds-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adadiamonds-com/openapi/adadiamonds-com-search-api-openapi.yml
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
  domain: adadiamonds.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Jan 27 19:05:59 2027 GMT
  host: adadiamonds.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 27 19:05:59 2027 GMT
  host: www.adadiamonds.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ada Diamonds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ada Diamonds, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ada Diamonds
provider_slug: adadiamonds-com
slug: adadiamonds-com-domain-security
source_filename: adadiamonds-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adadiamonds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.adadiamonds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: adadiamonds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adadiamonds-com/security/adadiamonds-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Jewelry
- Lab Diamonds
- Engagement Rings
- New York
- E-Commerce
---
