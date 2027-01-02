---
api_specs:
- filename: iconik-assets-api-openapi.yml
  format: yaml
  label: iconik Assets API
  slug: iconik-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconik/openapi/iconik-assets-api-openapi.yml
- filename: iconik-collections-api-openapi.yml
  format: yaml
  label: iconik Collections API
  slug: iconik-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconik/openapi/iconik-collections-api-openapi.yml
- filename: iconik-files-api-openapi.yml
  format: yaml
  label: iconik Files API
  slug: iconik-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconik/openapi/iconik-files-api-openapi.yml
- filename: iconik-jobs-api-openapi.yml
  format: yaml
  label: iconik Jobs API
  slug: iconik-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconik/openapi/iconik-jobs-api-openapi.yml
- filename: iconik-metadata-api-openapi.yml
  format: yaml
  label: iconik Metadata API
  slug: iconik-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconik/openapi/iconik-metadata-api-openapi.yml
- filename: iconik-search-api-openapi.yml
  format: yaml
  label: iconik Search API
  slug: iconik-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconik/openapi/iconik-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "'digicert.com"
  - 0 issue "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issue "comodoca.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iconik.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 23 21:46:55 2027 GMT
  host: www.iconik.io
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
- cert_expires: Feb 16 13:08:43 2027 GMT
  host: app.iconik.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 13:24:51 2027 GMT
  host: eu.iconik.io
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
name: iconik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iconik, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: iconik
provider_slug: iconik
slug: iconik-domain-security
source_filename: iconik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iconik.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:46:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.iconik.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:08:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eu.iconik.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 13:24:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iconik.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"'digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iconik/security/iconik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Media Asset Management
- MAM
- Video
- Media
- Cloud Storage
- Metadata
- Search
- Assets
---
