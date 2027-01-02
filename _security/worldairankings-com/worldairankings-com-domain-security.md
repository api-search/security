---
api_specs:
- filename: worldairankings-com-badges-api-openapi.yml
  format: yaml
  label: World AI Rankings Badges API
  slug: worldairankings-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldairankings-com/openapi/worldairankings-com-badges-api-openapi.yml
- filename: worldairankings-com-ranking-api-openapi.yml
  format: yaml
  label: World AI Rankings Ranking API
  slug: worldairankings-com-ranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldairankings-com/openapi/worldairankings-com-ranking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: worldairankings.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 08:26:08 2027 GMT
  host: worldairankings.com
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
- cert_expires: Mar  5 08:25:38 2027 GMT
  host: api.worldairankings.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: World AI Rankings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for World AI Rankings, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: World AI Rankings
provider_slug: worldairankings-com
slug: worldairankings-com-domain-security
source_filename: worldairankings-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worldairankings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:26:08 2027 GMT\n  hsts: null\n- host: api.worldairankings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:25:38 2027 GMT\n  hsts: null\ndomains:\n- domain: worldairankings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worldairankings-com/security/worldairankings-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Rankings
- Open Data
- Models
---
