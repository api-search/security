---
api_specs:
- filename: a2aregistry-org-a2a-registry-api-api-openapi.yml
  format: yaml
  label: A2A Registry A2A Registry API
  slug: a2aregistry-org-a2a-registry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-a2a-registry-api-api-openapi.yml
- filename: a2aregistry-org-admin-api-openapi.yml
  format: yaml
  label: A2A Registry Admin API
  slug: a2aregistry-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-admin-api-openapi.yml
- filename: a2aregistry-org-agents-api-openapi.yml
  format: yaml
  label: A2A Registry Agents API
  slug: a2aregistry-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-agents-api-openapi.yml
- filename: a2aregistry-org-categories-api-openapi.yml
  format: yaml
  label: A2A Registry Categories API
  slug: a2aregistry-org-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-categories-api-openapi.yml
- filename: a2aregistry-org-health-api-openapi.yml
  format: yaml
  label: A2A Registry Health API
  slug: a2aregistry-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-health-api-openapi.yml
- filename: a2aregistry-org-stats-api-openapi.yml
  format: yaml
  label: A2A Registry Stats API
  slug: a2aregistry-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: a2aregistry.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 21:01:15 2027 GMT
  host: a2aregistry.org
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
name: A2A Registry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A2A Registry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: A2A Registry
provider_slug: a2aregistry-org
slug: a2aregistry-org-domain-security
source_filename: a2aregistry-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a2aregistry.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:01:15 2027 GMT\n  hsts: false\ndomains:\n- domain: a2aregistry.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a2aregistry-org/security/a2aregistry-org-domain-security.yml
summary_line: TLSv1.3
tags:
- A2A
- Agent Registry
- AI Agents
- Agent Discovery
- Agent Cards
- MCP
---
