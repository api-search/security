---
api_specs:
- filename: trendsagi-com-ads-integrations-api-openapi.yml
  format: yaml
  label: TrendsAGI Ads Integrations API
  slug: trendsagi-com-ads-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-ads-integrations-api-openapi.yml
- filename: trendsagi-com-agent-guardrails-api-openapi.yml
  format: yaml
  label: TrendsAGI Agent Guardrails API
  slug: trendsagi-com-agent-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-agent-guardrails-api-openapi.yml
- filename: trendsagi-com-agents-api-openapi.yml
  format: yaml
  label: TrendsAGI Agents API
  slug: trendsagi-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-agents-api-openapi.yml
- filename: trendsagi-com-configuration-api-openapi.yml
  format: yaml
  label: TrendsAGI Configuration API
  slug: trendsagi-com-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-configuration-api-openapi.yml
- filename: trendsagi-com-context-injection-api-openapi.yml
  format: yaml
  label: TrendsAGI Context Injection API
  slug: trendsagi-com-context-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-context-injection-api-openapi.yml
- filename: trendsagi-com-export-api-openapi.yml
  format: yaml
  label: TrendsAGI Export API
  slug: trendsagi-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-export-api-openapi.yml
- filename: trendsagi-com-integrations-api-openapi.yml
  format: yaml
  label: TrendsAGI Integrations API
  slug: trendsagi-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-integrations-api-openapi.yml
- filename: trendsagi-com-public-api-openapi.yml
  format: yaml
  label: TrendsAGI Public API
  slug: trendsagi-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-public-api-openapi.yml
- filename: trendsagi-com-recommendations-api-openapi.yml
  format: yaml
  label: TrendsAGI Recommendations API
  slug: trendsagi-com-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-recommendations-api-openapi.yml
- filename: trendsagi-com-signal-discovery-api-openapi.yml
  format: yaml
  label: TrendsAGI Signal Discovery API
  slug: trendsagi-com-signal-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-signal-discovery-api-openapi.yml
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
  domain: trendsagi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 18 02:12:48 2027 GMT
  host: trendsagi.com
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
- cert_expires: Jan 18 12:15:32 2027 GMT
  host: api.trendsagi.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TrendsAGI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrendsAGI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TrendsAGI
provider_slug: trendsagi-com
slug: trendsagi-com-domain-security
source_filename: trendsagi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trendsagi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:12:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trendsagi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:15:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trendsagi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trendsagi-com/security/trendsagi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Trend Intelligence
- Marketing
- Real-Time Data
---
