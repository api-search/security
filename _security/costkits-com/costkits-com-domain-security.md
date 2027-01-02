---
api_specs:
- filename: costkits-com-bill-analysis-api-openapi.yml
  format: yaml
  label: CostKits Bill Analysis API
  slug: costkits-com-bill-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-bill-analysis-api-openapi.yml
- filename: costkits-com-cost-estimation-api-openapi.yml
  format: yaml
  label: CostKits Cost Estimation API
  slug: costkits-com-cost-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-cost-estimation-api-openapi.yml
- filename: costkits-com-coverage-rules-api-openapi.yml
  format: yaml
  label: CostKits Coverage Rules API
  slug: costkits-com-coverage-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-coverage-rules-api-openapi.yml
- filename: costkits-com-demo-api-openapi.yml
  format: yaml
  label: CostKits Demo API
  slug: costkits-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-demo-api-openapi.yml
- filename: costkits-com-procedure-ontology-api-openapi.yml
  format: yaml
  label: CostKits Procedure Ontology API
  slug: costkits-com-procedure-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-procedure-ontology-api-openapi.yml
- filename: costkits-com-provider-graph-api-openapi.yml
  format: yaml
  label: CostKits Provider Graph API
  slug: costkits-com-provider-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costkits-com/openapi/costkits-com-provider-graph-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: costkits.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 29 10:12:50 2027 GMT
  host: www.costkits.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: mcp.costkits.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 28 00:09:20 2027 GMT
  host: api.costkits.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CostKits Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CostKits, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CostKits
provider_slug: costkits-com
slug: costkits-com-domain-security
source_filename: costkits-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.costkits.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 10:12:50 2027 GMT\n  hsts: false\n- host: mcp.costkits.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\n- host: api.costkits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 00:09:20 2027 GMT\n  hsts: null\ndomains:\n- domain: costkits.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/costkits-com/security/costkits-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Medical Billing
- Healthcare Costs
- Price Transparency
- Caregivers
- Insurance
- MCP
---
