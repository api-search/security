---
api_specs:
- filename: offweb-dev-about-api-openapi.yml
  format: yaml
  label: offweb About API
  slug: offweb-dev-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-about-api-openapi.yml
- filename: offweb-dev-capabilities-api-openapi.yml
  format: yaml
  label: offweb Capabilities API
  slug: offweb-dev-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-capabilities-api-openapi.yml
- filename: offweb-dev-fetch-api-openapi.yml
  format: yaml
  label: offweb Fetch API
  slug: offweb-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-fetch-api-openapi.yml
- filename: offweb-dev-health-api-openapi.yml
  format: yaml
  label: offweb Health API
  slug: offweb-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-health-api-openapi.yml
- filename: offweb-dev-stats-api-openapi.yml
  format: yaml
  label: offweb Stats API
  slug: offweb-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: offweb.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 08:30:09 2027 GMT
  host: offweb.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: offweb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for offweb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: offweb
provider_slug: offweb-dev
slug: offweb-dev-domain-security
source_filename: offweb-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: offweb.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:30:09 2027 GMT\n  hsts: null\ndomains:\n- domain: offweb.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/offweb-dev/security/offweb-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Gemini Protocol
- Gopher
- IPFS
- Fetch
- AI Agents
- MCP
- x402
- Signed Receipts
---
