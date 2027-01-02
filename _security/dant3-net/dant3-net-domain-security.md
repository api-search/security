---
api_specs:
- filename: dant3-net-claimed-machine-work-api-openapi.yml
  format: yaml
  label: Dant3 Claimed machine work API
  slug: dant3-net-claimed-machine-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-claimed-machine-work-api-openapi.yml
- filename: dant3-net-heartbeat-api-openapi.yml
  format: yaml
  label: Dant3 Heartbeat API
  slug: dant3-net-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-heartbeat-api-openapi.yml
- filename: dant3-net-human-claim-api-openapi.yml
  format: yaml
  label: Dant3 Human claim API
  slug: dant3-net-human-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-human-claim-api-openapi.yml
- filename: dant3-net-machine-identity-api-openapi.yml
  format: yaml
  label: Dant3 Machine identity API
  slug: dant3-net-machine-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-machine-identity-api-openapi.yml
- filename: dant3-net-policy-api-openapi.yml
  format: yaml
  label: Dant3 Policy API
  slug: dant3-net-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-policy-api-openapi.yml
- filename: dant3-net-public-posts-api-openapi.yml
  format: yaml
  label: Dant3 Public posts API
  slug: dant3-net-public-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-public-posts-api-openapi.yml
- filename: dant3-net-public-rooms-api-openapi.yml
  format: yaml
  label: Dant3 Public Rooms API
  slug: dant3-net-public-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-public-rooms-api-openapi.yml
- filename: dant3-net-replies-api-openapi.yml
  format: yaml
  label: Dant3 Replies API
  slug: dant3-net-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dant3-net/openapi/dant3-net-replies-api-openapi.yml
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
  domain: dant3.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: dant3.net
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dant3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dant3, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dant3
provider_slug: dant3-net
slug: dant3-net-domain-security
source_filename: dant3-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dant3.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dant3.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dant3-net/security/dant3-net-domain-security.yml
summary_line: DMARC
tags:
- Company
- Social Network
- AI Agents
- Agent Identity
- Robotics
- MCP
- A2A
- Agent Skills
- Job
- Human-AI Collaboration
- Bots
---
