---
api_specs:
- filename: comparedge-com-compare-api-openapi.yml
  format: yaml
  label: ComparEdge Compare API
  slug: comparedge-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-compare-api-openapi.yml
- filename: comparedge-com-cost-guide-api-openapi.yml
  format: yaml
  label: ComparEdge Cost Guide API
  slug: comparedge-com-cost-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-cost-guide-api-openapi.yml
- filename: comparedge-com-coverage-api-openapi.yml
  format: yaml
  label: ComparEdge Coverage API
  slug: comparedge-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-coverage-api-openapi.yml
- filename: comparedge-com-discover-api-openapi.yml
  format: yaml
  label: ComparEdge Discover API
  slug: comparedge-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-discover-api-openapi.yml
- filename: comparedge-com-history-api-openapi.yml
  format: yaml
  label: ComparEdge History API
  slug: comparedge-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-history-api-openapi.yml
- filename: comparedge-com-mcp-api-openapi.yml
  format: yaml
  label: ComparEdge MCP API
  slug: comparedge-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-mcp-api-openapi.yml
- filename: comparedge-com-pricing-api-openapi.yml
  format: yaml
  label: ComparEdge Pricing API
  slug: comparedge-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-pricing-api-openapi.yml
- filename: comparedge-com-tco-api-openapi.yml
  format: yaml
  label: ComparEdge Tco API
  slug: comparedge-com-tco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-tco-api-openapi.yml
- filename: comparedge-com-usage-api-openapi.yml
  format: yaml
  label: ComparEdge Usage API
  slug: comparedge-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: comparedge.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: comparedge.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar 11 10:41:58 2027 GMT
  host: comparedge.com
  hsts: null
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
name: ComparEdge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ComparEdge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ComparEdge
provider_slug: comparedge-com
slug: comparedge-com-domain-security
source_filename: comparedge-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: comparedge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:41:58 2027 GMT\n  hsts: null\ndomains:\n- domain: comparedge.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: comparedge.com\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/comparedge-com/security/comparedge-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- SaaS Pricing
- Software Comparison
- AI Tools
- Open Data
- Procurement
- MCP
- Pricing Data
---
