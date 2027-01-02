---
api_specs:
- filename: fchq-io-creators-api-openapi.yml
  format: yaml
  label: FCHQ Creators API
  slug: fchq-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-creators-api-openapi.yml
- filename: fchq-io-discover-api-openapi.yml
  format: yaml
  label: FCHQ Discover API
  slug: fchq-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-discover-api-openapi.yml
- filename: fchq-io-fortnite-api-openapi.yml
  format: yaml
  label: FCHQ Fortnite API
  slug: fchq-io-fortnite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-fortnite-api-openapi.yml
- filename: fchq-io-genres-api-openapi.yml
  format: yaml
  label: FCHQ Genres API
  slug: fchq-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-genres-api-openapi.yml
- filename: fchq-io-maps-api-openapi.yml
  format: yaml
  label: FCHQ Maps API
  slug: fchq-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-maps-api-openapi.yml
- filename: fchq-io-meta-api-openapi.yml
  format: yaml
  label: FCHQ Meta API
  slug: fchq-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-meta-api-openapi.yml
- filename: fchq-io-search-api-openapi.yml
  format: yaml
  label: FCHQ Search API
  slug: fchq-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fchq.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 05:15:01 2027 GMT
  host: fchq.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FCHQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FCHQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FCHQ
provider_slug: fchq-io
slug: fchq-io-domain-security
source_filename: fchq-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fchq.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:15:01 2027 GMT\n  hsts: false\ndomains:\n- domain: fchq.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fchq-io/security/fchq-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Gaming
- Fortnite
- Analytics
- Game Data
- MCP
- Creators
- Metrics
---
