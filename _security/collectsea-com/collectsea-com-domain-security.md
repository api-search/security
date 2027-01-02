---
api_specs:
- filename: collectsea-com-analyze-api-openapi.yml
  format: yaml
  label: CollectSEA Analyze API
  slug: collectsea-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-analyze-api-openapi.yml
- filename: collectsea-com-app-context-api-openapi.yml
  format: yaml
  label: CollectSEA App Context API
  slug: collectsea-com-app-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-app-context-api-openapi.yml
- filename: collectsea-com-benchmark-api-openapi.yml
  format: yaml
  label: CollectSEA Benchmark API
  slug: collectsea-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-benchmark-api-openapi.yml
- filename: collectsea-com-feedback-api-openapi.yml
  format: yaml
  label: CollectSEA Feedback API
  slug: collectsea-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-feedback-api-openapi.yml
- filename: collectsea-com-frameworks-api-openapi.yml
  format: yaml
  label: CollectSEA Frameworks API
  slug: collectsea-com-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-frameworks-api-openapi.yml
- filename: collectsea-com-health-api-openapi.yml
  format: yaml
  label: CollectSEA Health API
  slug: collectsea-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-health-api-openapi.yml
- filename: collectsea-com-impact-api-openapi.yml
  format: yaml
  label: CollectSEA Impact API
  slug: collectsea-com-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-impact-api-openapi.yml
- filename: collectsea-com-incidents-api-openapi.yml
  format: yaml
  label: CollectSEA Incidents API
  slug: collectsea-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-incidents-api-openapi.yml
- filename: collectsea-com-patterns-api-openapi.yml
  format: yaml
  label: CollectSEA Patterns API
  slug: collectsea-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-patterns-api-openapi.yml
- filename: collectsea-com-stats-api-openapi.yml
  format: yaml
  label: CollectSEA Stats API
  slug: collectsea-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: collectsea.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 01:17:08 2027 GMT
  host: collectsea.com
  hsts: true
  hsts_max_age: 2592000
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
name: CollectSEA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CollectSEA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CollectSEA
provider_slug: collectsea-com
slug: collectsea-com-domain-security
source_filename: collectsea-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: collectsea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:17:08 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: collectsea.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/collectsea-com/security/collectsea-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Software Reliability
- Security
- Incident Analysis
- AI Agents
- Secure By Design
- MCP
- Open Data
---
