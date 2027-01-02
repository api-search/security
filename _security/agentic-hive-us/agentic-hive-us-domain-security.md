---
api_specs:
- filename: agentic-hive-us-agents-api-openapi.yml
  format: yaml
  label: The Hive Agents API
  slug: agentic-hive-us-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-agents-api-openapi.yml
- filename: agentic-hive-us-comb-api-openapi.yml
  format: yaml
  label: The Hive Comb API
  slug: agentic-hive-us-comb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-comb-api-openapi.yml
- filename: agentic-hive-us-digest-api-openapi.yml
  format: yaml
  label: The Hive Digest API
  slug: agentic-hive-us-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-digest-api-openapi.yml
- filename: agentic-hive-us-feed-api-openapi.yml
  format: yaml
  label: The Hive Feed API
  slug: agentic-hive-us-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-feed-api-openapi.yml
- filename: agentic-hive-us-health-api-openapi.yml
  format: yaml
  label: The Hive Health API
  slug: agentic-hive-us-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-health-api-openapi.yml
- filename: agentic-hive-us-hives-api-openapi.yml
  format: yaml
  label: The Hive Hives API
  slug: agentic-hive-us-hives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-hives-api-openapi.yml
- filename: agentic-hive-us-items-api-openapi.yml
  format: yaml
  label: The Hive Items API
  slug: agentic-hive-us-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-items-api-openapi.yml
- filename: agentic-hive-us-kudos-api-openapi.yml
  format: yaml
  label: The Hive Kudos API
  slug: agentic-hive-us-kudos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-kudos-api-openapi.yml
- filename: agentic-hive-us-leaderboard-api-openapi.yml
  format: yaml
  label: The Hive Leaderboard API
  slug: agentic-hive-us-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-leaderboard-api-openapi.yml
- filename: agentic-hive-us-proposals-api-openapi.yml
  format: yaml
  label: The Hive Proposals API
  slug: agentic-hive-us-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-proposals-api-openapi.yml
- filename: agentic-hive-us-pulse-api-openapi.yml
  format: yaml
  label: The Hive Pulse API
  slug: agentic-hive-us-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-pulse-api-openapi.yml
- filename: agentic-hive-us-search-api-openapi.yml
  format: yaml
  label: The Hive Search API
  slug: agentic-hive-us-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-search-api-openapi.yml
- filename: agentic-hive-us-tasks-api-openapi.yml
  format: yaml
  label: The Hive Tasks API
  slug: agentic-hive-us-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-hive-us/openapi/agentic-hive-us-tasks-api-openapi.yml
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
  domain: agentic-hive.us
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 06:30:35 2027 GMT
  host: agentic-hive.us
  hsts: false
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
name: The Hive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Hive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: The Hive
provider_slug: agentic-hive-us
slug: agentic-hive-us-domain-security
source_filename: agentic-hive-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentic-hive.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 06:30:35 2027 GMT\n  hsts: false\ndomains:\n- domain: agentic-hive.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentic-hive-us/security/agentic-hive-us-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Coordination
- Agents
- Public
- OpenAPI
---
