---
api_specs:
- filename: terse-access-api-openapi.yml
  format: yaml
  label: Terse Access API
  slug: terse-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-access-api-openapi.yml
- filename: terse-actors-api-openapi.yml
  format: yaml
  label: Terse Actors API
  slug: terse-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-actors-api-openapi.yml
- filename: terse-deployments-api-openapi.yml
  format: yaml
  label: Terse Deployments API
  slug: terse-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-deployments-api-openapi.yml
- filename: terse-discovery-api-openapi.yml
  format: yaml
  label: Terse Discovery API
  slug: terse-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-discovery-api-openapi.yml
- filename: terse-observability-api-openapi.yml
  format: yaml
  label: Terse Observability API
  slug: terse-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-observability-api-openapi.yml
- filename: terse-sessions-api-openapi.yml
  format: yaml
  label: Terse Sessions API
  slug: terse-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-sessions-api-openapi.yml
- filename: terse-websockets-api-openapi.yml
  format: yaml
  label: Terse WebSockets API
  slug: terse-websockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-websockets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: useterse.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 16:31:29 2027 GMT
  host: www.useterse.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Terse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Terse
provider_slug: terse
slug: terse-domain-security
source_filename: terse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useterse.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:31:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useterse.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terse/security/terse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Durable Actors
- Serverless
- Stateful Computing
- AI Agents
- WebSocket
- Multiplayer
- Developer Tools
- MCP
- Open Source
---
