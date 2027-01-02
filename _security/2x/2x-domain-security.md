---
api_specs:
- filename: 2x-alignment-api-openapi.yml
  format: yaml
  label: 2X Alignment API
  slug: 2x-alignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-alignment-api-openapi.yml
- filename: 2x-api-keys-api-openapi.yml
  format: yaml
  label: 2X API Keys API
  slug: 2x-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-api-keys-api-openapi.yml
- filename: 2x-clients-api-openapi.yml
  format: yaml
  label: 2X Clients API
  slug: 2x-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-clients-api-openapi.yml
- filename: 2x-documentation-api-openapi.yml
  format: yaml
  label: 2X Documentation API
  slug: 2x-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-documentation-api-openapi.yml
- filename: 2x-health-api-openapi.yml
  format: yaml
  label: 2X Health API
  slug: 2x-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-health-api-openapi.yml
- filename: 2x-portfolios-api-openapi.yml
  format: yaml
  label: 2X Portfolios API
  slug: 2x-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-portfolios-api-openapi.yml
- filename: 2x-root-api-openapi.yml
  format: yaml
  label: 2X Root API
  slug: 2x-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-root-api-openapi.yml
- filename: 2x-status-api-openapi.yml
  format: yaml
  label: 2X Status API
  slug: 2x-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-status-api-openapi.yml
- filename: 2x-streams-api-openapi.yml
  format: yaml
  label: 2X Streams API
  slug: 2x-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-streams-api-openapi.yml
- filename: 2x-topics-api-openapi.yml
  format: yaml
  label: 2X Topics API
  slug: 2x-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2x/openapi/2x-topics-api-openapi.yml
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
  domain: 2x.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: knownwell.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 25 01:35:26 2027 GMT
  host: 2x.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 05:46:02 2027 GMT
  host: api.knownwell.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:45:57 2027 GMT
  host: mcp.knownwell.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 2X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2X, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 2X
provider_slug: 2x
slug: 2x-domain-security
source_filename: 2x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2x.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:35:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.knownwell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:46:02 2027 GMT\n  hsts: null\n- host: mcp.knownwell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:45:57 2027 GMT\n  hsts: null\ndomains:\n- domain: 2x.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: knownwell.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2x/security/2x-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Marketing as a Service
- B2B
- MarTech
- Marketing Operations
- Consulting
- Artificial Intelligence
- Go-To-Market
- Revenue Operations
- Commercial Intelligence
- Customer Success
- AI Agents
- Demand Generation
---
