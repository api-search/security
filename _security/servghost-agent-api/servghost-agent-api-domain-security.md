---
api_specs:
- filename: servghost-agent-api-account-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Account API
  slug: servghost-agent-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-account-api-openapi.yml
- filename: servghost-agent-api-catalog-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Catalog API
  slug: servghost-agent-api-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-catalog-api-openapi.yml
- filename: servghost-agent-api-domains-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Domains API
  slug: servghost-agent-api-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-domains-api-openapi.yml
- filename: servghost-agent-api-locations-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Locations API
  slug: servghost-agent-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-locations-api-openapi.yml
- filename: servghost-agent-api-orders-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Orders API
  slug: servghost-agent-api-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-orders-api-openapi.yml
- filename: servghost-agent-api-quote-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Quote API
  slug: servghost-agent-api-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-quote-api-openapi.yml
- filename: servghost-agent-api-servers-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Servers API
  slug: servghost-agent-api-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-servers-api-openapi.yml
- filename: servghost-agent-api-servghost-agent-api-api-openapi.yml
  format: yaml
  label: ServGhost Agent API ServGhost Agent API
  slug: servghost-agent-api-servghost-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-servghost-agent-api-api-openapi.yml
- filename: servghost-agent-api-top-up-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Top Up API
  slug: servghost-agent-api-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-top-up-api-openapi.yml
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
  domain: servghost.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 10:38:56 2027 GMT
  host: servghost.com
  hsts: null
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
name: ServGhost Agent API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ServGhost Agent API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ServGhost Agent API
provider_slug: servghost-agent-api
slug: servghost-agent-api-domain-security
source_filename: servghost-agent-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: servghost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:38:56 2027 GMT\n  hsts: null\ndomains:\n- domain: servghost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/servghost-agent-api/security/servghost-agent-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud Infrastructure
- VPS hosting
- Dedicated Servers
- GPU Compute
- AI Compute
- Domain Registration
- Privacy
- anonymous hosting
- offshore hosting
- Crypto Payments
- Agent-Native
- MCP
- x402
---
