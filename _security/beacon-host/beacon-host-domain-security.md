---
api_specs:
- filename: beacon-host-account-api-openapi.yml
  format: yaml
  label: beacon.host Account API
  slug: beacon-host-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-account-api-openapi.yml
- filename: beacon-host-auth-api-openapi.yml
  format: yaml
  label: beacon.host Auth API
  slug: beacon-host-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-auth-api-openapi.yml
- filename: beacon-host-billing-api-openapi.yml
  format: yaml
  label: beacon.host Billing API
  slug: beacon-host-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-billing-api-openapi.yml
- filename: beacon-host-sites-api-openapi.yml
  format: yaml
  label: beacon.host Sites API
  slug: beacon-host-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-sites-api-openapi.yml
- filename: beacon-host-storage-api-openapi.yml
  format: yaml
  label: beacon.host Storage API
  slug: beacon-host-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-storage-api-openapi.yml
- filename: beacon-host-versions-api-openapi.yml
  format: yaml
  label: beacon.host Versions API
  slug: beacon-host-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-versions-api-openapi.yml
- filename: beacon-host-workers-api-openapi.yml
  format: yaml
  label: beacon.host Workers API
  slug: beacon-host-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-workers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beacon.host
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:28:45 2027 GMT
  host: beacon.host
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: beacon.host Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for beacon.host, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: beacon.host
provider_slug: beacon-host
slug: beacon-host-domain-security
source_filename: beacon-host-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beacon.host\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:28:45 2027 GMT\n  hsts: false\ndomains:\n- domain: beacon.host\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beacon-host/security/beacon-host-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Web Hosting
- Static Sites
- Serverless
- AI Agents
- MCP
- Cloudflare Workers
- Developer Tools
---
