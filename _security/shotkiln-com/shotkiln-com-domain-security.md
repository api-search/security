---
api_specs:
- filename: shotkiln-com-billing-api-openapi.yml
  format: yaml
  label: shotkiln-com Billing API
  slug: shotkiln-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-billing-api-openapi.yml
- filename: shotkiln-com-checkout-api-openapi.yml
  format: yaml
  label: shotkiln-com Checkout API
  slug: shotkiln-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-checkout-api-openapi.yml
- filename: shotkiln-com-keys-api-openapi.yml
  format: yaml
  label: shotkiln-com Keys API
  slug: shotkiln-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-keys-api-openapi.yml
- filename: shotkiln-com-mcp-api-openapi.yml
  format: yaml
  label: shotkiln-com MCP API
  slug: shotkiln-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-mcp-api-openapi.yml
- filename: shotkiln-com-og-api-openapi.yml
  format: yaml
  label: shotkiln-com Og API
  slug: shotkiln-com-og-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-og-api-openapi.yml
- filename: shotkiln-com-pdf-api-openapi.yml
  format: yaml
  label: shotkiln-com PDF API
  slug: shotkiln-com-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-pdf-api-openapi.yml
- filename: shotkiln-com-screenshot-api-openapi.yml
  format: yaml
  label: shotkiln-com Screenshot API
  slug: shotkiln-com-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-screenshot-api-openapi.yml
- filename: shotkiln-com-usage-api-openapi.yml
  format: yaml
  label: shotkiln-com Usage API
  slug: shotkiln-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotkiln-com/openapi/shotkiln-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: shotkiln.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 13:18:57 2027 GMT
  host: shotkiln.com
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
name: shotkiln-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for shotkiln-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: shotkiln-com
provider_slug: shotkiln-com
slug: shotkiln-com-domain-security
source_filename: shotkiln-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shotkiln.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:18:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shotkiln.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shotkiln-com/security/shotkiln-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Screenshots
- Web
- Automation
---
