---
api_specs:
- filename: govgazette-com-documents-api-openapi.yml
  format: yaml
  label: GovGazette Documents API
  slug: govgazette-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-documents-api-openapi.yml
- filename: govgazette-com-exclusions-api-openapi.yml
  format: yaml
  label: GovGazette Exclusions API
  slug: govgazette-com-exclusions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-exclusions-api-openapi.yml
- filename: govgazette-com-freshness-api-openapi.yml
  format: yaml
  label: GovGazette Freshness API
  slug: govgazette-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-freshness-api-openapi.yml
- filename: govgazette-com-govgazette-api-openapi.yml
  format: yaml
  label: GovGazette Gov Gazette API
  slug: govgazette-com-govgazette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-govgazette-api-openapi.yml
- filename: govgazette-com-match-api-openapi.yml
  format: yaml
  label: GovGazette Match API
  slug: govgazette-com-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-match-api-openapi.yml
- filename: govgazette-com-opportunities-api-openapi.yml
  format: yaml
  label: GovGazette Opportunities API
  slug: govgazette-com-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-opportunities-api-openapi.yml
- filename: govgazette-com-records-api-openapi.yml
  format: yaml
  label: GovGazette Records API
  slug: govgazette-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-records-api-openapi.yml
- filename: govgazette-com-search-api-openapi.yml
  format: yaml
  label: GovGazette Search API
  slug: govgazette-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-search-api-openapi.yml
- filename: govgazette-com-status-api-openapi.yml
  format: yaml
  label: GovGazette Status API
  slug: govgazette-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: govgazette.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 06:43:13 2027 GMT
  host: govgazette.com
  hsts: true
  hsts_max_age: 63072000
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
name: GovGazette Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GovGazette, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: GovGazette
provider_slug: govgazette-com
slug: govgazette-com-domain-security
source_filename: govgazette-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: govgazette.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:43:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: govgazette.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govgazette-com/security/govgazette-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Government
- Procurement
- Contracts
- Data
---
