---
api_specs:
- filename: ingest0r-com-comps-api-openapi.yml
  format: yaml
  label: ingest0r Comps API
  slug: ingest0r-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingest0r-com/openapi/ingest0r-com-comps-api-openapi.yml
- filename: ingest0r-com-dossier-api-openapi.yml
  format: yaml
  label: ingest0r Dossier API
  slug: ingest0r-com-dossier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingest0r-com/openapi/ingest0r-com-dossier-api-openapi.yml
- filename: ingest0r-com-parcel-api-openapi.yml
  format: yaml
  label: ingest0r Parcel API
  slug: ingest0r-com-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingest0r-com/openapi/ingest0r-com-parcel-api-openapi.yml
- filename: ingest0r-com-search-api-openapi.yml
  format: yaml
  label: ingest0r Search API
  slug: ingest0r-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingest0r-com/openapi/ingest0r-com-search-api-openapi.yml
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
  domain: ingest0r.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 21:37:45 2027 GMT
  host: api.ingest0r.com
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
name: ingest0r Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ingest0r, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: ingest0r
provider_slug: ingest0r-com
slug: ingest0r-com-domain-security
source_filename: ingest0r-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.ingest0r.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:37:45 2027 GMT\n  hsts: null\ndomains:\n- domain: ingest0r.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ingest0r-com/security/ingest0r-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Property Records
- Property Data
- Public Records
- Open Data
- Government Data
- Geocoding
- Property Tax
- Building Permits
- Comparable Sales
- Valuation
- x402
- Agentic Commerce
- MCP
- A2A
- Agent-Native
- Chicago
- Illinois
- Land Parcels
---
