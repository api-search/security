---
api_specs:
- filename: utmkit-co-analytics-api-openapi.yml
  format: yaml
  label: UTMKit Analytics API
  slug: utmkit-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-analytics-api-openapi.yml
- filename: utmkit-co-campaigns-api-openapi.yml
  format: yaml
  label: UTMKit Campaigns API
  slug: utmkit-co-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-campaigns-api-openapi.yml
- filename: utmkit-co-conversions-api-openapi.yml
  format: yaml
  label: UTMKit Conversions API
  slug: utmkit-co-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-conversions-api-openapi.yml
- filename: utmkit-co-links-api-openapi.yml
  format: yaml
  label: UTMKit Links API
  slug: utmkit-co-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-links-api-openapi.yml
- filename: utmkit-co-reports-api-openapi.yml
  format: yaml
  label: UTMKit Reports API
  slug: utmkit-co-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-reports-api-openapi.yml
- filename: utmkit-co-rules-api-openapi.yml
  format: yaml
  label: UTMKit Rules API
  slug: utmkit-co-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-rules-api-openapi.yml
- filename: utmkit-co-tags-api-openapi.yml
  format: yaml
  label: UTMKit Tags API
  slug: utmkit-co-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: utmkit.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 22:16:51 2027 GMT
  host: utmkit.co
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
- cert_expires: Feb  8 19:56:10 2027 GMT
  host: docs.utmkit.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  1 23:36:45 2027 GMT
  host: app.utmkit.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UTMKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UTMKit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: UTMKit
provider_slug: utmkit-co
slug: utmkit-co-domain-security
source_filename: utmkit-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: utmkit.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:16:51 2027 GMT\n  hsts: false\n- host: docs.utmkit.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:56:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.utmkit.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:36:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: utmkit.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utmkit-co/security/utmkit-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- UTM
- URL Shorteners
- Artificial Intelligence
- Analytics
---
