---
api_specs:
- filename: federal-reserve-category-api-openapi.yml
  format: yaml
  label: Federal Reserve Category API
  slug: federal-reserve-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-category-api-openapi.yml
- filename: federal-reserve-related-tags-api-openapi.yml
  format: yaml
  label: Federal Reserve Related Tags API
  slug: federal-reserve-related-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-related-tags-api-openapi.yml
- filename: federal-reserve-release-api-openapi.yml
  format: yaml
  label: Federal Reserve Release API
  slug: federal-reserve-release-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-release-api-openapi.yml
- filename: federal-reserve-releases-api-openapi.yml
  format: yaml
  label: Federal Reserve Releases API
  slug: federal-reserve-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-releases-api-openapi.yml
- filename: federal-reserve-series-api-openapi.yml
  format: yaml
  label: Federal Reserve Series API
  slug: federal-reserve-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-series-api-openapi.yml
- filename: federal-reserve-source-api-openapi.yml
  format: yaml
  label: Federal Reserve Source API
  slug: federal-reserve-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-source-api-openapi.yml
- filename: federal-reserve-sources-api-openapi.yml
  format: yaml
  label: Federal Reserve Sources API
  slug: federal-reserve-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-sources-api-openapi.yml
- filename: federal-reserve-tags-api-openapi.yml
  format: yaml
  label: Federal Reserve Tags API
  slug: federal-reserve-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-reserve/openapi/federal-reserve-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: federalreserve.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stlouisfed.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 22 19:43:46 2027 GMT
  host: www.federalreserve.gov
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
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: fred.stlouisfed.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: api.stlouisfed.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Federal Reserve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Federal Reserve, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Federal Reserve
provider_slug: federal-reserve
slug: federal-reserve-domain-security
source_filename: federal-reserve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.federalreserve.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fred.stlouisfed.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: null\n- host: api.stlouisfed.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: federalreserve.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: stlouisfed.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/federal-reserve/security/federal-reserve-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Economics
- Federal Government
- Finance
- Data
- Economic Indicators
---
