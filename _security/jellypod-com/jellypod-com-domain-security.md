---
api_specs:
- filename: jellypod-com-api-openapi.json
  format: json
  label: Jellypod API API
  slug: jellypod-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jellypod-com/openapi/_original/jellypod-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jellypod.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  7 01:27:16 2027 GMT
  host: jellypod.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 03:39:07 2027 GMT
  host: docs.jellypod.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 03:39:07 2027 GMT
  host: api.jellypod.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jellypod, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jellypod, Inc., probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jellypod, Inc.
provider_slug: jellypod-com
slug: jellypod-com-domain-security
source_filename: jellypod-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jellypod.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:27:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.jellypod.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.jellypod.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: jellypod.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jellypod-com/security/jellypod-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcast creation
- Content Automation
- Enterprise content platform
---
