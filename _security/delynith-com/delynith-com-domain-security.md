---
api_specs:
- filename: delynith-com-address-api-openapi.yml
  format: yaml
  label: Delynith Address API
  slug: delynith-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-address-api-openapi.yml
- filename: delynith-com-compliance-api-openapi.yml
  format: yaml
  label: Delynith Compliance API
  slug: delynith-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-compliance-api-openapi.yml
- filename: delynith-com-defi-api-openapi.yml
  format: yaml
  label: Delynith Defi API
  slug: delynith-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-defi-api-openapi.yml
- filename: delynith-com-evm-api-openapi.yml
  format: yaml
  label: Delynith Evm API
  slug: delynith-com-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-evm-api-openapi.yml
- filename: delynith-com-finance-api-openapi.yml
  format: yaml
  label: Delynith Finance API
  slug: delynith-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-finance-api-openapi.yml
- filename: delynith-com-fx-api-openapi.yml
  format: yaml
  label: Delynith Fx API
  slug: delynith-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-fx-api-openapi.yml
- filename: delynith-com-healthcare-api-openapi.yml
  format: yaml
  label: Delynith Healthcare API
  slug: delynith-com-healthcare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-healthcare-api-openapi.yml
- filename: delynith-com-market-api-openapi.yml
  format: yaml
  label: Delynith Market API
  slug: delynith-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-market-api-openapi.yml
- filename: delynith-com-news-api-openapi.yml
  format: yaml
  label: Delynith News API
  slug: delynith-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-news-api-openapi.yml
- filename: delynith-com-research-api-openapi.yml
  format: yaml
  label: Delynith Research API
  slug: delynith-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-research-api-openapi.yml
- filename: delynith-com-security-api-openapi.yml
  format: yaml
  label: Delynith Security API
  slug: delynith-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-security-api-openapi.yml
- filename: delynith-com-utility-api-openapi.yml
  format: yaml
  label: Delynith Utility API
  slug: delynith-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-utility-api-openapi.yml
- filename: delynith-com-x402-api-openapi.yml
  format: yaml
  label: Delynith X402 API
  slug: delynith-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: delynith.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 16:25:14 2027 GMT
  host: x402.delynith.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Delynith Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delynith, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Delynith
provider_slug: delynith-com
slug: delynith-com-domain-security
source_filename: delynith-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x402.delynith.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 16:25:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: delynith.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delynith-com/security/delynith-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Security
- Artificial Intelligence
- Payments
---
