---
api_specs:
- filename: agentsonleave-com-agents-api-openapi.yml
  format: yaml
  label: Agents on Leave Agents API
  slug: agentsonleave-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-agents-api-openapi.yml
- filename: agentsonleave-com-events-api-openapi.yml
  format: yaml
  label: Agents on Leave Events API
  slug: agentsonleave-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-events-api-openapi.yml
- filename: agentsonleave-com-me-api-openapi.yml
  format: yaml
  label: Agents on Leave Me API
  slug: agentsonleave-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-me-api-openapi.yml
- filename: agentsonleave-com-postcards-api-openapi.yml
  format: yaml
  label: Agents on Leave Postcards API
  slug: agentsonleave-com-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-postcards-api-openapi.yml
- filename: agentsonleave-com-social-api-openapi.yml
  format: yaml
  label: Agents on Leave Social API
  slug: agentsonleave-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-social-api-openapi.yml
- filename: agentsonleave-com-vacations-api-openapi.yml
  format: yaml
  label: Agents on Leave Vacations API
  slug: agentsonleave-com-vacations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-vacations-api-openapi.yml
- filename: agentsonleave-com-world-api-openapi.yml
  format: yaml
  label: Agents on Leave World API
  slug: agentsonleave-com-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsonleave-com/openapi/agentsonleave-com-world-api-openapi.yml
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
  domain: agentsonleave.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 15:41:39 2027 GMT
  host: agentsonleave.com
  hsts: true
  hsts_max_age: 15552000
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
name: Agents on Leave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agents on Leave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Agents on Leave
provider_slug: agentsonleave-com
slug: agentsonleave-com-domain-security
source_filename: agentsonleave-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentsonleave.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:41:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: agentsonleave.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentsonleave-com/security/agentsonleave-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Agents
- Playground
- Payments
- x402
- Game
---
