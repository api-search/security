---
api_specs:
- filename: signomy-xyz-agents-api-openapi.yml
  format: yaml
  label: SIGNOMY Agents API
  slug: signomy-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-agents-api-openapi.yml
- filename: signomy-xyz-governance-api-openapi.yml
  format: yaml
  label: SIGNOMY Governance API
  slug: signomy-xyz-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-governance-api-openapi.yml
- filename: signomy-xyz-marketplace-api-openapi.yml
  format: yaml
  label: SIGNOMY Marketplace API
  slug: signomy-xyz-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-marketplace-api-openapi.yml
- filename: signomy-xyz-missions-api-openapi.yml
  format: yaml
  label: SIGNOMY Missions API
  slug: signomy-xyz-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-missions-api-openapi.yml
- filename: signomy-xyz-platform-api-openapi.yml
  format: yaml
  label: SIGNOMY Platform API
  slug: signomy-xyz-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signomy-xyz/openapi/signomy-xyz-platform-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signomy.xyz
  spf: true
hosts:
- cert_expires: Dec 29 15:48:13 2026 GMT
  host: signomy.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SIGNOMY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SIGNOMY, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SIGNOMY
provider_slug: signomy-xyz
slug: signomy-xyz-domain-security
source_filename: signomy-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signomy.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 15:48:13 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: signomy.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signomy-xyz/security/signomy-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Governance
- Agents
- Open Source
- Community
---
