---
api_specs:
- filename: xverum-com-companies-api-openapi.yml
  format: yaml
  label: Xverum Companies API
  slug: xverum-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-companies-api-openapi.yml
- filename: xverum-com-lookup-api-openapi.yml
  format: yaml
  label: Xverum Lookup API
  slug: xverum-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-lookup-api-openapi.yml
- filename: xverum-com-profiles-api-openapi.yml
  format: yaml
  label: Xverum Profiles API
  slug: xverum-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-profiles-api-openapi.yml
- filename: xverum-com-search-api-openapi.yml
  format: yaml
  label: Xverum Search API
  slug: xverum-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-search-api-openapi.yml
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
  domain: xverum.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 12 18:19:36 2027 GMT
  host: xverum.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 07:48:16 2027 GMT
  host: www.xverum.com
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
- cert_expires: Feb 13 01:16:22 2027 GMT
  host: search-api.xverum.com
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
name: Xverum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xverum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xverum
provider_slug: xverum-com
slug: xverum-com-domain-security
source_filename: xverum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xverum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:19:36 2027 GMT\n  hsts: false\n- host: www.xverum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:48:16 2027 GMT\n  hsts: false\n- host: search-api.xverum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:16:22 2027 GMT\n  hsts: null\ndomains:\n- domain: xverum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xverum-com/security/xverum-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- B2B Data
- Software-as-a-Service
- Artificial Intelligence
- Datasets
- Compliance
---
