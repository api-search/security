---
api_specs:
- filename: switchboardfinance-com-au-a2a-api-openapi.yml
  format: yaml
  label: Switchboard Finance A2a API
  slug: switchboardfinance-com-au-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-a2a-api-openapi.yml
- filename: switchboardfinance-com-au-documents-api-openapi.yml
  format: yaml
  label: Switchboard Finance Documents API
  slug: switchboardfinance-com-au-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-documents-api-openapi.yml
- filename: switchboardfinance-com-au-eligibility-api-openapi.yml
  format: yaml
  label: Switchboard Finance Eligibility API
  slug: switchboardfinance-com-au-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-eligibility-api-openapi.yml
- filename: switchboardfinance-com-au-enquiry-api-openapi.yml
  format: yaml
  label: Switchboard Finance Enquiry API
  slug: switchboardfinance-com-au-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-enquiry-api-openapi.yml
- filename: switchboardfinance-com-au-health-api-openapi.yml
  format: yaml
  label: Switchboard Finance Health API
  slug: switchboardfinance-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-health-api-openapi.yml
- filename: switchboardfinance-com-au-mcp-api-openapi.yml
  format: yaml
  label: Switchboard Finance MCP API
  slug: switchboardfinance-com-au-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-mcp-api-openapi.yml
- filename: switchboardfinance-com-au-products-api-openapi.yml
  format: yaml
  label: Switchboard Finance Products API
  slug: switchboardfinance-com-au-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-products-api-openapi.yml
- filename: switchboardfinance-com-au-search-api-openapi.yml
  format: yaml
  label: Switchboard Finance Search API
  slug: switchboardfinance-com-au-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: switchboardfinance.com.au
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  3 04:39:45 2027 GMT
  host: switchboardfinance.com.au
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 04:17:21 2027 GMT
  host: api.switchboardfinance.com.au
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
name: Switchboard Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Switchboard Finance, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Switchboard Finance
provider_slug: switchboardfinance-com-au
slug: switchboardfinance-com-au-domain-security
source_filename: switchboardfinance-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: switchboardfinance.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.switchboardfinance.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:17:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: switchboardfinance.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/switchboardfinance-com-au/security/switchboardfinance-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Brokerage
- Australia
- Non-Bank
- Small Business
---
