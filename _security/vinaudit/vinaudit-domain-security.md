---
api_specs:
- filename: vinaudit-getownershipcost-php-api-openapi.yml
  format: yaml
  label: VINaudit Getownershipcost.php API
  slug: vinaudit-getownershipcost-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-getownershipcost-php-api-openapi.yml
- filename: vinaudit-pullreport-api-openapi.yml
  format: yaml
  label: VINaudit Pullreport API
  slug: vinaudit-pullreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-pullreport-api-openapi.yml
- filename: vinaudit-query-api-openapi.yml
  format: yaml
  label: VINaudit Query API
  slug: vinaudit-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-query-api-openapi.yml
- filename: vinaudit-report-api-openapi.yml
  format: yaml
  label: VINaudit Report API
  slug: vinaudit-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-report-api-openapi.yml
- filename: vinaudit-selections-api-openapi.yml
  format: yaml
  label: VINaudit Selections API
  slug: vinaudit-selections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-selections-api-openapi.yml
- filename: vinaudit-specifications-api-openapi.yml
  format: yaml
  label: VINaudit Specifications API
  slug: vinaudit-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-specifications-api-openapi.yml
- filename: vinaudit-market-value-api-openapi.yml
  format: yaml
  label: VINaudit Market Value API
  slug: vinaudit-market-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinaudit/openapi/vinaudit-market-value-api-openapi.yml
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
  domain: vinaudit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 18:12:34 2027 GMT
  host: www.vinaudit.com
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
- cert_expires: Jan 20 18:12:34 2027 GMT
  host: specifications.vinaudit.com
  hsts: null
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
- cert_expires: Jan 20 18:12:34 2027 GMT
  host: api.vinaudit.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VINaudit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VINaudit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VINaudit
provider_slug: vinaudit
slug: vinaudit-domain-security
source_filename: vinaudit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vinaudit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:12:34 2027 GMT\n  hsts: false\n- host: specifications.vinaudit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:12:34 2027 GMT\n  hsts: null\n- host: api.vinaudit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:12:34 2027 GMT\n  hsts: false\ndomains:\n- domain: vinaudit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vinaudit/security/vinaudit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vehicle History
- VIN Decoding
- Automotive
- NMVTIS
- Vehicle Specifications
- Market Value
- Recall Data
- REST
---
