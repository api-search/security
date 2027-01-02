---
api_specs:
- filename: vatfind-com-checks-api-openapi.yml
  format: yaml
  label: VATFind Checks API
  slug: vatfind-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-checks-api-openapi.yml
- filename: vatfind-com-companies-api-openapi.yml
  format: yaml
  label: VATFind Companies API
  slug: vatfind-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-companies-api-openapi.yml
- filename: vatfind-com-countries-api-openapi.yml
  format: yaml
  label: VATFind Countries API
  slug: vatfind-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-countries-api-openapi.yml
- filename: vatfind-com-meta-api-openapi.yml
  format: yaml
  label: VATFind Meta API
  slug: vatfind-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-meta-api-openapi.yml
- filename: vatfind-com-monitoring-api-openapi.yml
  format: yaml
  label: VATFind Monitoring API
  slug: vatfind-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-monitoring-api-openapi.yml
- filename: vatfind-com-usage-api-openapi.yml
  format: yaml
  label: VATFind Usage API
  slug: vatfind-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-usage-api-openapi.yml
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
  domain: vatfind.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 21:41:18 2027 GMT
  host: vatfind.com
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
name: VATFind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VATFind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VATFind
provider_slug: vatfind-com
slug: vatfind-com-domain-security
source_filename: vatfind-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vatfind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 21:41:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vatfind.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vatfind-com/security/vatfind-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- VAT
- Lookup
- Compliance
- Data
---
