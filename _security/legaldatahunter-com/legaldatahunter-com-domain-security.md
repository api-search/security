---
api_specs:
- filename: legaldatahunter-com-admin-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Admin API
  slug: legaldatahunter-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-admin-api-openapi.yml
- filename: legaldatahunter-com-api-keys-api-openapi.yml
  format: yaml
  label: Legal Data Hunter API Keys API
  slug: legaldatahunter-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-api-keys-api-openapi.yml
- filename: legaldatahunter-com-auth-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Auth API
  slug: legaldatahunter-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-auth-api-openapi.yml
- filename: legaldatahunter-com-billing-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Billing API
  slug: legaldatahunter-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-billing-api-openapi.yml
- filename: legaldatahunter-com-contributors-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Contributors API
  slug: legaldatahunter-com-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-contributors-api-openapi.yml
- filename: legaldatahunter-com-discover-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Discover API
  slug: legaldatahunter-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-discover-api-openapi.yml
- filename: legaldatahunter-com-documents-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Documents API
  slug: legaldatahunter-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-documents-api-openapi.yml
- filename: legaldatahunter-com-oauth-api-openapi.yml
  format: yaml
  label: Legal Data Hunter OAuth API
  slug: legaldatahunter-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-oauth-api-openapi.yml
- filename: legaldatahunter-com-resolve-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Resolve API
  slug: legaldatahunter-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-resolve-api-openapi.yml
- filename: legaldatahunter-com-search-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Search API
  slug: legaldatahunter-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-search-api-openapi.yml
- filename: legaldatahunter-com-stats-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Stats API
  slug: legaldatahunter-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-stats-api-openapi.yml
- filename: legaldatahunter-com-team-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Team API
  slug: legaldatahunter-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-team-api-openapi.yml
- filename: legaldatahunter-com-usage-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Usage API
  slug: legaldatahunter-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: legaldatahunter.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 17:08:42 2027 GMT
  host: legaldatahunter.com
  hsts: null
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
name: Legal Data Hunter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Legal Data Hunter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Legal Data Hunter
provider_slug: legaldatahunter-com
slug: legaldatahunter-com-domain-security
source_filename: legaldatahunter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: legaldatahunter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:08:42 2027 GMT\n  hsts: null\ndomains:\n- domain: legaldatahunter.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/legaldatahunter-com/security/legaldatahunter-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Legal Tech
- Data
- Search
- Artificial Intelligence
- Law
---
