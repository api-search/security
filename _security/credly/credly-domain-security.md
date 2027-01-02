---
api_specs:
- filename: credly-badge-templates-api-openapi.yml
  format: yaml
  label: Credly Badge Templates API
  slug: credly-badge-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credly/openapi/credly-badge-templates-api-openapi.yml
- filename: credly-events-api-openapi.yml
  format: yaml
  label: Credly Events API
  slug: credly-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credly/openapi/credly-events-api-openapi.yml
- filename: credly-issued-badges-api-openapi.yml
  format: yaml
  label: Credly Issued Badges API
  slug: credly-issued-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credly/openapi/credly-issued-badges-api-openapi.yml
- filename: credly-obi-recipients-api-openapi.yml
  format: yaml
  label: Credly OBI Recipients API
  slug: credly-obi-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credly/openapi/credly-obi-recipients-api-openapi.yml
- filename: credly-organizations-api-openapi.yml
  format: yaml
  label: Credly Organizations API
  slug: credly-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credly/openapi/credly-organizations-api-openapi.yml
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
  domain: credly.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: credly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.credly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.credly.com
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
name: Credly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Credly
provider_slug: credly
slug: credly-domain-security
source_filename: credly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: credly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.credly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.credly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: credly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/credly/security/credly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Credentials
- Open Badges
- Badging
- Certification
- Verifiable Credentials
- Pearson
---
