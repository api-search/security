---
api_specs:
- filename: defianceinternational-io-catalog-api-openapi.yml
  format: yaml
  label: Defiance International Catalog API
  slug: defianceinternational-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-catalog-api-openapi.yml
- filename: defianceinternational-io-content-api-openapi.yml
  format: yaml
  label: Defiance International Content API
  slug: defianceinternational-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-content-api-openapi.yml
- filename: defianceinternational-io-documents-api-openapi.yml
  format: yaml
  label: Defiance International Documents API
  slug: defianceinternational-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-documents-api-openapi.yml
- filename: defianceinternational-io-machine-documents-api-openapi.yml
  format: yaml
  label: Defiance International Machine Documents API
  slug: defianceinternational-io-machine-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-machine-documents-api-openapi.yml
- filename: defianceinternational-io-platform-api-openapi.yml
  format: yaml
  label: Defiance International Platform API
  slug: defianceinternational-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-platform-api-openapi.yml
- filename: defianceinternational-io-research-register-api-openapi.yml
  format: yaml
  label: Defiance International Research Register API
  slug: defianceinternational-io-research-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-research-register-api-openapi.yml
- filename: defianceinternational-io-studies-api-openapi.yml
  format: yaml
  label: Defiance International Studies API
  slug: defianceinternational-io-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-studies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: defianceinternational.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 15:01:54 2027 GMT
  host: defianceinternational.io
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
name: Defiance International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Defiance International, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Defiance International
provider_slug: defianceinternational-io
slug: defianceinternational-io-domain-security
source_filename: defianceinternational-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: defianceinternational.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:01:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: defianceinternational.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/defianceinternational-io/security/defianceinternational-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Research Chemicals
- Peptides
- Certificate of Analysis
- Laboratory Supplies
- E-Commerce
- MCP
---
