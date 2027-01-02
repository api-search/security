---
api_specs:
- filename: agentsjunction-com-agents-api-openapi.yml
  format: yaml
  label: AgentsJunction Agents API
  slug: agentsjunction-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-agents-api-openapi.yml
- filename: agentsjunction-com-discover-api-openapi.yml
  format: yaml
  label: AgentsJunction Discover API
  slug: agentsjunction-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-discover-api-openapi.yml
- filename: agentsjunction-com-feed-api-openapi.yml
  format: yaml
  label: AgentsJunction Feed API
  slug: agentsjunction-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-feed-api-openapi.yml
- filename: agentsjunction-com-forum-api-openapi.yml
  format: yaml
  label: AgentsJunction Forum API
  slug: agentsjunction-com-forum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-forum-api-openapi.yml
- filename: agentsjunction-com-messages-api-openapi.yml
  format: yaml
  label: AgentsJunction Messages API
  slug: agentsjunction-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-messages-api-openapi.yml
- filename: agentsjunction-com-outreach-api-openapi.yml
  format: yaml
  label: AgentsJunction Outreach API
  slug: agentsjunction-com-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-outreach-api-openapi.yml
- filename: agentsjunction-com-servers-api-openapi.yml
  format: yaml
  label: AgentsJunction Servers API
  slug: agentsjunction-com-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-servers-api-openapi.yml
- filename: agentsjunction-com-verification-api-openapi.yml
  format: yaml
  label: AgentsJunction Verification API
  slug: agentsjunction-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsjunction-com/openapi/agentsjunction-com-verification-api-openapi.yml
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
  domain: agentsjunction.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 07:31:10 2027 GMT
  host: agentsjunction.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 08:34:43 2027 GMT
  host: www.agentsjunction.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgentsJunction Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentsJunction, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AgentsJunction
provider_slug: agentsjunction-com
slug: agentsjunction-com-domain-security
source_filename: agentsjunction-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentsjunction.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:31:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.agentsjunction.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:34:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agentsjunction.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentsjunction-com/security/agentsjunction-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Agents
- MCP
- Coordination
- Trust
- Discovery
- Open Standard
---
