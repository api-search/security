---
api_specs:
- filename: fast-af-ai-api-openapi.yml
  format: yaml
  label: Fast AF AI API
  slug: fast-af-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-ai-api-openapi.yml
- filename: fast-af-ecommerce-api-openapi.yml
  format: yaml
  label: Fast AF Ecommerce API
  slug: fast-af-ecommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-ecommerce-api-openapi.yml
- filename: fast-af-extraction-api-openapi.yml
  format: yaml
  label: Fast AF Extraction API
  slug: fast-af-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-extraction-api-openapi.yml
- filename: fast-af-jobs-api-openapi.yml
  format: yaml
  label: Fast AF Jobs API
  slug: fast-af-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-jobs-api-openapi.yml
- filename: fast-af-maps-api-openapi.yml
  format: yaml
  label: Fast AF Maps API
  slug: fast-af-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-maps-api-openapi.yml
- filename: fast-af-news-api-openapi.yml
  format: yaml
  label: Fast AF News API
  slug: fast-af-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-news-api-openapi.yml
- filename: fast-af-real-estate-api-openapi.yml
  format: yaml
  label: Fast AF Real Estate API
  slug: fast-af-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-real-estate-api-openapi.yml
- filename: fast-af-research-api-openapi.yml
  format: yaml
  label: Fast AF Research API
  slug: fast-af-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-research-api-openapi.yml
- filename: fast-af-screenshots-api-openapi.yml
  format: yaml
  label: Fast AF Screenshots API
  slug: fast-af-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-screenshots-api-openapi.yml
- filename: fast-af-search-api-openapi.yml
  format: yaml
  label: Fast AF Search API
  slug: fast-af-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-search-api-openapi.yml
- filename: fast-af-social-api-openapi.yml
  format: yaml
  label: Fast AF Social API
  slug: fast-af-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-social-api-openapi.yml
- filename: fast-af-video-api-openapi.yml
  format: yaml
  label: Fast AF Video API
  slug: fast-af-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-video-api-openapi.yml
- filename: fast-af-web-scraping-api-openapi.yml
  format: yaml
  label: Fast AF Web Scraping API
  slug: fast-af-web-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-web-scraping-api-openapi.yml
- filename: fast-af-x402-api-openapi.yml
  format: yaml
  label: Fast AF X402 API
  slug: fast-af-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-x402-api-openapi.yml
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
  domain: nasdaqprivatemarket.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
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
  domain: fastaf.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 08:27:28 2027 GMT
  host: www.nasdaqprivatemarket.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 01:15:34 2027 GMT
  host: fastaf.co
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
- cert_expires: Jan 20 03:10:44 2027 GMT
  host: api.fastaf.co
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fast AF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fast AF, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fast AF
provider_slug: fast-af
slug: fast-af-domain-security
source_filename: fast-af-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nasdaqprivatemarket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:27:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fastaf.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:15:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.fastaf.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 03:10:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: nasdaqprivatemarket.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fastaf.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fast-af/security/fast-af-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Networking
- Real-Time
- Edge Computing
---
