---
api_specs:
- filename: encore-dev-apps-api-openapi.yml
  format: yaml
  label: Encore Apps API
  slug: encore-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encore-dev/openapi/encore-dev-apps-api-openapi.yml
- filename: encore-dev-encore-api-openapi.yml
  format: yaml
  label: Encore API
  slug: encore-dev-encore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encore-dev/openapi/encore-dev-encore-api-openapi.yml
- filename: encore-dev-encore-framework-api-api-openapi.yml
  format: yaml
  label: Encore Framework API
  slug: encore-dev-encore-framework-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encore-dev/openapi/encore-dev-encore-framework-api-api-openapi.yml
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
  domain: encore.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: encore.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 02:38:26 2027 GMT
  host: www.encore.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 00:19:48 2027 GMT
  host: encore.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 03:23:28 2027 GMT
  host: encore.dev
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
name: Encore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Encore, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Encore
provider_slug: encore-dev
slug: encore-dev-domain-security
source_filename: encore-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.encore.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:38:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: encore.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 00:19:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: encore.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:23:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: encore.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: encore.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/encore-dev/security/encore-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Backend
- Framework
- Cloud
- TypeScript
- Go
- Developer Tools
- Infrastructure from Code
- Microservices
- Observability
- Multi-Cloud
---
