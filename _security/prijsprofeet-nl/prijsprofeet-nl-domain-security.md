---
api_specs:
- filename: prijsprofeet-nl-deals-api-openapi.yml
  format: yaml
  label: PrijsProfeet Deals API
  slug: prijsprofeet-nl-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-deals-api-openapi.yml
- filename: prijsprofeet-nl-health-api-openapi.yml
  format: yaml
  label: PrijsProfeet Health API
  slug: prijsprofeet-nl-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-health-api-openapi.yml
- filename: prijsprofeet-nl-matching-api-openapi.yml
  format: yaml
  label: PrijsProfeet Matching API
  slug: prijsprofeet-nl-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-matching-api-openapi.yml
- filename: prijsprofeet-nl-partners-api-openapi.yml
  format: yaml
  label: PrijsProfeet Partners API
  slug: prijsprofeet-nl-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-partners-api-openapi.yml
- filename: prijsprofeet-nl-private-label-api-openapi.yml
  format: yaml
  label: PrijsProfeet Private Label API
  slug: prijsprofeet-nl-private-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-private-label-api-openapi.yml
- filename: prijsprofeet-nl-products-api-openapi.yml
  format: yaml
  label: PrijsProfeet Products API
  slug: prijsprofeet-nl-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-products-api-openapi.yml
- filename: prijsprofeet-nl-reports-api-openapi.yml
  format: yaml
  label: PrijsProfeet Reports API
  slug: prijsprofeet-nl-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-reports-api-openapi.yml
- filename: prijsprofeet-nl-search-api-openapi.yml
  format: yaml
  label: PrijsProfeet Search API
  slug: prijsprofeet-nl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-search-api-openapi.yml
- filename: prijsprofeet-nl-shelf-prices-api-openapi.yml
  format: yaml
  label: PrijsProfeet Shelf Prices API
  slug: prijsprofeet-nl-shelf-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-shelf-prices-api-openapi.yml
- filename: prijsprofeet-nl-sla-api-openapi.yml
  format: yaml
  label: PrijsProfeet Sla API
  slug: prijsprofeet-nl-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-sla-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prijsprofeet.nl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prijsprofeet.be
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 02:13:20 2027 GMT
  host: prijsprofeet.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 02:13:20 2027 GMT
  host: www.prijsprofeet.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 06:55:42 2027 GMT
  host: www.prijsprofeet.be
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PrijsProfeet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrijsProfeet, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PrijsProfeet
provider_slug: prijsprofeet-nl
slug: prijsprofeet-nl-domain-security
source_filename: prijsprofeet-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prijsprofeet.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:13:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.prijsprofeet.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:13:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.prijsprofeet.be\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:55:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prijsprofeet.nl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: prijsprofeet.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prijsprofeet-nl/security/prijsprofeet-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Price Comparison
- Supermarket Deals
- Dutch
- E-Commerce
- Retail
---
