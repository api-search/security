---
api_specs:
- filename: photoproof-io-devices-api-openapi.yml
  format: yaml
  label: photoproof.io Devices API
  slug: photoproof-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-devices-api-openapi.yml
- filename: photoproof-io-events-api-openapi.yml
  format: yaml
  label: photoproof.io Events API
  slug: photoproof-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-events-api-openapi.yml
- filename: photoproof-io-galleries-api-openapi.yml
  format: yaml
  label: photoproof.io Galleries API
  slug: photoproof-io-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-galleries-api-openapi.yml
- filename: photoproof-io-health-api-openapi.yml
  format: yaml
  label: photoproof.io Health API
  slug: photoproof-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-health-api-openapi.yml
- filename: photoproof-io-hooks-api-openapi.yml
  format: yaml
  label: photoproof.io Hooks API
  slug: photoproof-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-hooks-api-openapi.yml
- filename: photoproof-io-license-api-openapi.yml
  format: yaml
  label: photoproof.io License API
  slug: photoproof-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-license-api-openapi.yml
- filename: photoproof-io-me-api-openapi.yml
  format: yaml
  label: photoproof.io Me API
  slug: photoproof-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-me-api-openapi.yml
- filename: photoproof-io-pages-api-openapi.yml
  format: yaml
  label: photoproof.io Pages API
  slug: photoproof-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-pages-api-openapi.yml
- filename: photoproof-io-plans-api-openapi.yml
  format: yaml
  label: photoproof.io Plans API
  slug: photoproof-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-plans-api-openapi.yml
- filename: photoproof-io-search-api-openapi.yml
  format: yaml
  label: photoproof.io Search API
  slug: photoproof-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-search-api-openapi.yml
- filename: photoproof-io-updates-api-openapi.yml
  format: yaml
  label: photoproof.io Updates API
  slug: photoproof-io-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-updates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-25'
    index:
    - alpn:
      - h3
      - h2
      target: photoproof.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: photoproof.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 08:49:56 2027 GMT
  host: photoproof.io
  hsts: true
  hsts_max_age: 31536000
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
name: photoproof.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for photoproof.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: photoproof.io
provider_slug: photoproof-io
slug: photoproof-io-domain-security
source_filename: photoproof-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: photoproof.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:49:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: photoproof.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: true\n    index:\n    - target: photoproof.io\n\
  \      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/photoproof-io/security/photoproof-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Photography
- Photo Proofing
- Client Galleries
- MCP
- OAuth
- Webhook
- Software-as-a-Service
---
