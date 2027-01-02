---
api_specs:
- filename: tcgdata-dev-account-api-openapi.yml
  format: yaml
  label: tcgdata-dev Account API
  slug: tcgdata-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-account-api-openapi.yml
- filename: tcgdata-dev-cards-api-openapi.yml
  format: yaml
  label: tcgdata-dev Cards API
  slug: tcgdata-dev-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-cards-api-openapi.yml
- filename: tcgdata-dev-catalogue-api-openapi.yml
  format: yaml
  label: tcgdata-dev Catalogue API
  slug: tcgdata-dev-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-catalogue-api-openapi.yml
- filename: tcgdata-dev-history-api-openapi.yml
  format: yaml
  label: tcgdata-dev History API
  slug: tcgdata-dev-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-history-api-openapi.yml
- filename: tcgdata-dev-images-api-openapi.yml
  format: yaml
  label: tcgdata-dev Images API
  slug: tcgdata-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-images-api-openapi.yml
- filename: tcgdata-dev-japanese-catalogue-api-openapi.yml
  format: yaml
  label: tcgdata-dev Japanese catalogue API
  slug: tcgdata-dev-japanese-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-japanese-catalogue-api-openapi.yml
- filename: tcgdata-dev-prices-api-openapi.yml
  format: yaml
  label: tcgdata-dev Prices API
  slug: tcgdata-dev-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-prices-api-openapi.yml
- filename: tcgdata-dev-readable-urls-api-openapi.yml
  format: yaml
  label: tcgdata-dev Readable URLs API
  slug: tcgdata-dev-readable-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-readable-urls-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tcgdata.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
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
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 14:44:49 2027 GMT
  host: tcgdata.dev
  hsts: false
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
- cert_expires: Mar  7 06:25:17 2027 GMT
  host: tcgdata-api.ottenniels1999.workers.dev
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: tcgdata-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tcgdata-dev, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: tcgdata-dev
provider_slug: tcgdata-dev
slug: tcgdata-dev-domain-security
source_filename: tcgdata-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tcgdata.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:44:49 2027 GMT\n  hsts: false\n- host: tcgdata-api.ottenniels1999.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:25:17 2027 GMT\n  hsts: null\ndomains:\n- domain: tcgdata.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tcgdata-dev/security/tcgdata-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Trading Cards
- Pricing
- Europe
---
