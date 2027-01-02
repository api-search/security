---
api_specs:
- filename: publicdata-au-backlog-api-openapi.yml
  format: yaml
  label: National Digital Backlog API
  slug: publicdata-au-backlog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-backlog-api-openapi.yml
- filename: publicdata-au-catalogue-api-openapi.yml
  format: yaml
  label: National Digital Catalogue API
  slug: publicdata-au-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-catalogue-api-openapi.yml
- filename: publicdata-au-dataset-api-openapi.yml
  format: yaml
  label: National Digital Dataset API
  slug: publicdata-au-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-dataset-api-openapi.yml
- filename: publicdata-au-explorer-api-openapi.yml
  format: yaml
  label: National Digital Explorer API
  slug: publicdata-au-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-explorer-api-openapi.yml
- filename: publicdata-au-query-api-openapi.yml
  format: yaml
  label: National Digital Query API
  slug: publicdata-au-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-query-api-openapi.yml
- filename: publicdata-au-version-api-openapi.yml
  format: yaml
  label: National Digital Version API
  slug: publicdata-au-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicdata-au/openapi/publicdata-au-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@nationaldigital.com.au"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: publicdata.au
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 00:29:19 2027 GMT
  host: publicdata.au
  hsts: true
  hsts_max_age: 15552000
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
name: National Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Digital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Digital
provider_slug: publicdata-au
slug: publicdata-au-domain-security
source_filename: publicdata-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: publicdata.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:29:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: publicdata.au\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@nationaldigital.com.au\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/publicdata-au/security/publicdata-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Open Data
- Australia
- Data
---
