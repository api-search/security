---
api_specs:
- filename: daxoom-com-analytics-api-openapi.yml
  format: yaml
  label: Daxoom Analytics API
  slug: daxoom-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daxoom-com/openapi/daxoom-com-analytics-api-openapi.yml
- filename: daxoom-com-api-keys-api-openapi.yml
  format: yaml
  label: Daxoom API Keys API
  slug: daxoom-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daxoom-com/openapi/daxoom-com-api-keys-api-openapi.yml
- filename: daxoom-com-businesses-api-openapi.yml
  format: yaml
  label: Daxoom Businesses API
  slug: daxoom-com-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daxoom-com/openapi/daxoom-com-businesses-api-openapi.yml
- filename: daxoom-com-categories-api-openapi.yml
  format: yaml
  label: Daxoom Categories API
  slug: daxoom-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daxoom-com/openapi/daxoom-com-categories-api-openapi.yml
- filename: daxoom-com-search-api-openapi.yml
  format: yaml
  label: Daxoom Search API
  slug: daxoom-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daxoom-com/openapi/daxoom-com-search-api-openapi.yml
- filename: daxoom-com-system-api-openapi.yml
  format: yaml
  label: Daxoom System API
  slug: daxoom-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daxoom-com/openapi/daxoom-com-system-api-openapi.yml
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
  domain: daxoom.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 11:26:45 2027 GMT
  host: www.daxoom.com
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
- cert_expires: Feb 27 12:37:56 2027 GMT
  host: daxoom.com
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
- cert_expires: Feb 27 13:12:39 2027 GMT
  host: api.daxoom.com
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
name: Daxoom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Daxoom, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Daxoom
provider_slug: daxoom-com
slug: daxoom-com-domain-security
source_filename: daxoom-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.daxoom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:26:45 2027 GMT\n  hsts: false\n- host: daxoom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:37:56 2027 GMT\n  hsts: false\n- host: api.daxoom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:12:39 2027 GMT\n  hsts: null\ndomains:\n- domain: daxoom.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daxoom-com/security/daxoom-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Local Business Data
- AI Agents
- Verified Profiles
- POS Integration
- Analytics
---
