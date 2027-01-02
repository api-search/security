---
api_specs:
- filename: wyndpath-com-account-api-openapi.yml
  format: yaml
  label: wyndpath-com Account API
  slug: wyndpath-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-account-api-openapi.yml
- filename: wyndpath-com-charge-api-openapi.yml
  format: yaml
  label: wyndpath-com Charge API
  slug: wyndpath-com-charge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-charge-api-openapi.yml
- filename: wyndpath-com-estimate-api-openapi.yml
  format: yaml
  label: wyndpath-com Estimate API
  slug: wyndpath-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-estimate-api-openapi.yml
- filename: wyndpath-com-geo-api-openapi.yml
  format: yaml
  label: wyndpath-com Geo API
  slug: wyndpath-com-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-geo-api-openapi.yml
- filename: wyndpath-com-healthz-api-openapi.yml
  format: yaml
  label: wyndpath-com Healthz API
  slug: wyndpath-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-healthz-api-openapi.yml
- filename: wyndpath-com-internal-api-openapi.yml
  format: yaml
  label: wyndpath-com Internal API
  slug: wyndpath-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-internal-api-openapi.yml
- filename: wyndpath-com-profiles-api-openapi.yml
  format: yaml
  label: wyndpath-com Profiles API
  slug: wyndpath-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-profiles-api-openapi.yml
- filename: wyndpath-com-requests-api-openapi.yml
  format: yaml
  label: wyndpath-com Requests API
  slug: wyndpath-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-requests-api-openapi.yml
- filename: wyndpath-com-stats-api-openapi.yml
  format: yaml
  label: wyndpath-com Stats API
  slug: wyndpath-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-stats-api-openapi.yml
- filename: wyndpath-com-target-api-openapi.yml
  format: yaml
  label: wyndpath-com Target API
  slug: wyndpath-com-target-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-target-api-openapi.yml
- filename: wyndpath-com-wyndpath-api-openapi.yml
  format: yaml
  label: wyndpath-com Wynd Path API
  slug: wyndpath-com-wyndpath-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyndpath-com/openapi/wyndpath-com-wyndpath-api-openapi.yml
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
  domain: wyndpath.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 19:57:37 2027 GMT
  host: wyndpath.com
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
- cert_expires: Jan 25 19:57:37 2027 GMT
  host: www.wyndpath.com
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
- cert_expires: Jan 25 19:57:37 2027 GMT
  host: api.wyndpath.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: wyndpath-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wyndpath-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: wyndpath-com
provider_slug: wyndpath-com
slug: wyndpath-com-domain-security
source_filename: wyndpath-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wyndpath.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:57:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.wyndpath.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:57:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wyndpath.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:57:37 2027 GMT\n  hsts: null\ndomains:\n- domain: wyndpath.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wyndpath-com/security/wyndpath-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web Scraping
- Data
- Automation
- Web
---
