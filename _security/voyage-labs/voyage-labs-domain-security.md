---
api_specs:
- filename: voyage-labs-agents-api-openapi.yml
  format: yaml
  label: Voyage Labs Agents API
  slug: voyage-labs-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-agents-api-openapi.yml
- filename: voyage-labs-booking-api-openapi.yml
  format: yaml
  label: Voyage Labs Booking API
  slug: voyage-labs-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-booking-api-openapi.yml
- filename: voyage-labs-health-api-openapi.yml
  format: yaml
  label: Voyage Labs Health API
  slug: voyage-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-health-api-openapi.yml
- filename: voyage-labs-hotels-api-openapi.yml
  format: yaml
  label: Voyage Labs Hotels API
  slug: voyage-labs-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-hotels-api-openapi.yml
- filename: voyage-labs-internal-api-openapi.yml
  format: yaml
  label: Voyage Labs Internal API
  slug: voyage-labs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-internal-api-openapi.yml
- filename: voyage-labs-reference-api-openapi.yml
  format: yaml
  label: Voyage Labs Reference API
  slug: voyage-labs-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-reference-api-openapi.yml
- filename: voyage-labs-search-api-openapi.yml
  format: yaml
  label: Voyage Labs Search API
  slug: voyage-labs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-search-api-openapi.yml
- filename: voyage-labs-traveller-api-openapi.yml
  format: yaml
  label: Voyage Labs Traveller API
  slug: voyage-labs-traveller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-traveller-api-openapi.yml
- filename: voyage-labs-r-api-openapi.yml
  format: yaml
  label: Voyage Labs R API
  slug: voyage-labs-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-r-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "0 issue \"amazon.com\""
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: voyagelabs.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 03:15:27 2027 GMT
  host: voyagelabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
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
name: Voyage Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voyage Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Voyage Labs
provider_slug: voyage-labs
slug: voyage-labs-domain-security
source_filename: voyage-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voyagelabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:15:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voyagelabs.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"0 issue \\\"amazon.com\\\"\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voyage-labs/security/voyage-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Travel
- Flights
- Hotels
- Search
- AI Agents
- MCP
- Travel Booking
---
