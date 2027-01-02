---
api_specs:
- filename: audience-account-api-openapi.yml
  format: yaml
  label: Audience Account API
  slug: audience-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-account-api-openapi.yml
- filename: audience-admin-api-openapi.yml
  format: yaml
  label: Audience Admin API
  slug: audience-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-admin-api-openapi.yml
- filename: audience-qr-api-openapi.yml
  format: yaml
  label: Audience Qr API
  slug: audience-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-qr-api-openapi.yml
- filename: audience-user-api-openapi.yml
  format: yaml
  label: Audience User API
  slug: audience-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-user-api-openapi.yml
- filename: audience-version-api-openapi.yml
  format: yaml
  label: Audience Version API
  slug: audience-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-version-api-openapi.yml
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
  domain: audience.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aptivada.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 31 20:40:35 2027 GMT
  host: developer.audience.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 13 23:59:59 2027 GMT
  host: api.aptivada.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Audience Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audience, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Audience
provider_slug: audience
slug: audience-domain-security
source_filename: audience-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.audience.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:40:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.aptivada.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: audience.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aptivada.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audience/security/audience-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Audiences
- Engagement
- Marketing
- Software-as-a-Service
---
