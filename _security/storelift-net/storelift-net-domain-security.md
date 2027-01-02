---
api_specs:
- filename: storelift-net-account-api-openapi.yml
  format: yaml
  label: Storelift Account API
  slug: storelift-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-account-api-openapi.yml
- filename: storelift-net-actions-api-openapi.yml
  format: yaml
  label: Storelift Actions API
  slug: storelift-net-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-actions-api-openapi.yml
- filename: storelift-net-apps-api-openapi.yml
  format: yaml
  label: Storelift Apps API
  slug: storelift-net-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-apps-api-openapi.yml
- filename: storelift-net-growth-api-openapi.yml
  format: yaml
  label: Storelift Growth API
  slug: storelift-net-growth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-growth-api-openapi.yml
- filename: storelift-net-hive-api-openapi.yml
  format: yaml
  label: Storelift Hive API
  slug: storelift-net-hive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-hive-api-openapi.yml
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
  domain: storelift.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: storelift.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Storelift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Storelift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Storelift
provider_slug: storelift-net
slug: storelift-net-domain-security
source_filename: storelift-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: storelift.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: storelift.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/storelift-net/security/storelift-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ASO
- Keyword Tracking
- App Intelligence
- Apple Ads Management
- Chrome Extension
- iPhone App
---
