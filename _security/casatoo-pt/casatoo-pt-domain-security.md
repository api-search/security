---
api_specs:
- filename: casatoo-pt-account-api-openapi.yml
  format: yaml
  label: Casatoo Account API
  slug: casatoo-pt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-account-api-openapi.yml
- filename: casatoo-pt-likes-api-openapi.yml
  format: yaml
  label: Casatoo Likes API
  slug: casatoo-pt-likes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-likes-api-openapi.yml
- filename: casatoo-pt-listings-api-openapi.yml
  format: yaml
  label: Casatoo Listings API
  slug: casatoo-pt-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-listings-api-openapi.yml
- filename: casatoo-pt-locations-api-openapi.yml
  format: yaml
  label: Casatoo Locations API
  slug: casatoo-pt-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-locations-api-openapi.yml
- filename: casatoo-pt-saved-searches-api-openapi.yml
  format: yaml
  label: Casatoo Saved searches API
  slug: casatoo-pt-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-saved-searches-api-openapi.yml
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
  domain: casatoo.pt
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 08:02:12 2027 GMT
  host: casatoo.pt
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
- cert_expires: Feb 27 12:24:45 2027 GMT
  host: api.casatoo.pt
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Casatoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Casatoo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Casatoo
provider_slug: casatoo-pt
slug: casatoo-pt-domain-security
source_filename: casatoo-pt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: casatoo.pt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:02:12 2027 GMT\n  hsts: false\n- host: api.casatoo.pt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:24:45 2027 GMT\n  hsts: null\ndomains:\n- domain: casatoo.pt\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/casatoo-pt/security/casatoo-pt-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Property Search
- Portugal
- Price Tracking
- Mortgage
- MCP
- AI Agents
---
