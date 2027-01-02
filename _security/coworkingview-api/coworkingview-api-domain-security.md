---
api_specs:
- filename: coworkingview-api-config-api-openapi.yml
  format: yaml
  label: CoworkingView API Config API
  slug: coworkingview-api-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-config-api-openapi.yml
- filename: coworkingview-api-facets-api-openapi.yml
  format: yaml
  label: CoworkingView API Facets API
  slug: coworkingview-api-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-facets-api-openapi.yml
- filename: coworkingview-api-geo-api-openapi.yml
  format: yaml
  label: CoworkingView API Geo API
  slug: coworkingview-api-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-geo-api-openapi.yml
- filename: coworkingview-api-health-api-openapi.yml
  format: yaml
  label: CoworkingView API Health API
  slug: coworkingview-api-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-health-api-openapi.yml
- filename: coworkingview-api-leads-api-openapi.yml
  format: yaml
  label: CoworkingView API Leads API
  slug: coworkingview-api-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-leads-api-openapi.yml
- filename: coworkingview-api-market-api-openapi.yml
  format: yaml
  label: CoworkingView API Market API
  slug: coworkingview-api-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-market-api-openapi.yml
- filename: coworkingview-api-operators-api-openapi.yml
  format: yaml
  label: CoworkingView API Operators API
  slug: coworkingview-api-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-operators-api-openapi.yml
- filename: coworkingview-api-places-api-openapi.yml
  format: yaml
  label: CoworkingView API Places API
  slug: coworkingview-api-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-places-api-openapi.yml
- filename: coworkingview-api-properties-api-openapi.yml
  format: yaml
  label: CoworkingView API Properties API
  slug: coworkingview-api-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-properties-api-openapi.yml
- filename: coworkingview-api-rankings-api-openapi.yml
  format: yaml
  label: CoworkingView API Rankings API
  slug: coworkingview-api-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-rankings-api-openapi.yml
- filename: coworkingview-api-search-api-openapi.yml
  format: yaml
  label: CoworkingView API Search API
  slug: coworkingview-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coworkingview-api/openapi/coworkingview-api-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: coworkingview.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 15 10:03:49 2027 GMT
  host: coworkingview.com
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
- cert_expires: Feb 25 12:23:39 2027 GMT
  host: mcp.coworkingview.com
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
- cert_expires: Feb 25 12:23:39 2027 GMT
  host: api.coworkingview.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CoworkingView API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoworkingView API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CoworkingView API
provider_slug: coworkingview-api
slug: coworkingview-api-domain-security
source_filename: coworkingview-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coworkingview.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:03:49 2027 GMT\n  hsts: null\n- host: mcp.coworkingview.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:23:39 2027 GMT\n  hsts: false\n- host: api.coworkingview.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:23:39 2027 GMT\n  hsts: null\ndomains:\n- domain: coworkingview.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild\
  \ \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coworkingview-api/security/coworkingview-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Co-Working
- Flexible Workspace
- Real Estate
- Location Services
- Search
- Comparison
- MCP
- Agent-Native
- Business
---
