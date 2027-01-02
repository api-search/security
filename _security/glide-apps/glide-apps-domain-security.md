---
api_specs:
- filename: glide-apps-stashes-api-openapi.yml
  format: yaml
  label: Glide Stashes API
  slug: glide-apps-stashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-stashes-api-openapi.yml
- filename: glide-apps-tables-api-openapi.yml
  format: yaml
  label: Glide Tables API
  slug: glide-apps-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-tables-api-openapi.yml
- filename: glide-apps-apps-api-openapi.yml
  format: yaml
  label: Glide Apps API
  slug: glide-apps-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-apps-api-openapi.yml
- filename: glide-apps-jobs-api-openapi.yml
  format: yaml
  label: Glide Jobs API
  slug: glide-apps-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-jobs-api-openapi.yml
- filename: glide-apps-me-api-openapi.yml
  format: yaml
  label: Glide Me API
  slug: glide-apps-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide-apps/openapi/glide-apps-me-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: glideapps.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 13 07:28:03 2027 GMT
  host: www.glideapps.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 17:00:42 2027 GMT
  host: apidocs.glideapps.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 15:43:28 2027 GMT
  host: api.glideapps.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Glide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glide, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Glide
provider_slug: glide-apps
slug: glide-apps-domain-security
source_filename: glide-apps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.glideapps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:28:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apidocs.glideapps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:00:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.glideapps.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 15:43:28 2027 GMT\n  hsts: null\ndomains:\n- domain: glideapps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glide-apps/security/glide-apps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- No-Code
- App Builder
- Tables
- Big Tables
- Data
- Artificial Intelligence
---
