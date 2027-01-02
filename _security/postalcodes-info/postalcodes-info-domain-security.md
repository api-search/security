---
api_specs:
- filename: postalcodes-info-downloads-api-openapi.yml
  format: yaml
  label: PostalCodes.info Downloads API
  slug: postalcodes-info-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-downloads-api-openapi.yml
- filename: postalcodes-info-lookup-pages-api-openapi.yml
  format: yaml
  label: PostalCodes.info Lookup Pages API
  slug: postalcodes-info-lookup-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-lookup-pages-api-openapi.yml
- filename: postalcodes-info-search-api-openapi.yml
  format: yaml
  label: PostalCodes.info Search API
  slug: postalcodes-info-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-search-api-openapi.yml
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
  domain: postalcodes.info
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 00:22:38 2027 GMT
  host: postalcodes.info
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
name: PostalCodes.info Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostalCodes.info, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PostalCodes.info
provider_slug: postalcodes-info
slug: postalcodes-info-domain-security
source_filename: postalcodes-info-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postalcodes.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:22:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: postalcodes.info\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postalcodes-info/security/postalcodes-info-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Postal Codes
- Geocoding
- Open Data
- Address Validation
- Logistics
---
