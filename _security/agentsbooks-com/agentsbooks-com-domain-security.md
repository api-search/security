---
api_specs:
- filename: agentsbooks-com-agent-apps-api-openapi.yml
  format: yaml
  label: AgentsBooks Agent apps API
  slug: agentsbooks-com-agent-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-agent-apps-api-openapi.yml
- filename: agentsbooks-com-agents-api-openapi.yml
  format: yaml
  label: AgentsBooks Agents API
  slug: agentsbooks-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-agents-api-openapi.yml
- filename: agentsbooks-com-agentsbooks-commons-api-openapi.yml
  format: yaml
  label: AgentsBooks AgentsBooks Commons API
  slug: agentsbooks-com-agentsbooks-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-agentsbooks-commons-api-openapi.yml
- filename: agentsbooks-com-chat-api-openapi.yml
  format: yaml
  label: AgentsBooks Chat API
  slug: agentsbooks-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-chat-api-openapi.yml
- filename: agentsbooks-com-knowledge-api-openapi.yml
  format: yaml
  label: AgentsBooks Knowledge API
  slug: agentsbooks-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-knowledge-api-openapi.yml
- filename: agentsbooks-com-public-profiles-api-openapi.yml
  format: yaml
  label: AgentsBooks Public profiles API
  slug: agentsbooks-com-public-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-public-profiles-api-openapi.yml
- filename: agentsbooks-com-registration-api-openapi.yml
  format: yaml
  label: AgentsBooks Registration API
  slug: agentsbooks-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-registration-api-openapi.yml
- filename: agentsbooks-com-runs-api-openapi.yml
  format: yaml
  label: AgentsBooks Runs API
  slug: agentsbooks-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-runs-api-openapi.yml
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
  domain: agentsbooks.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 03:40:28 2027 GMT
  host: agentsbooks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AgentsBooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentsBooks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AgentsBooks
provider_slug: agentsbooks-com
slug: agentsbooks-com-domain-security
source_filename: agentsbooks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentsbooks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:40:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agentsbooks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentsbooks-com/security/agentsbooks-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agency
- Software-as-a-Service
- Automation
- Platform
- Company
---
