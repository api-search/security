---
api_specs:
- filename: hoshin-app-analysis-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Analysis API
  slug: hoshin-app-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-analysis-api-openapi.yml
- filename: hoshin-app-cadences-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Cadences API
  slug: hoshin-app-cadences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-cadences-api-openapi.yml
- filename: hoshin-app-elements-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Elements API
  slug: hoshin-app-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-elements-api-openapi.yml
- filename: hoshin-app-exports-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Exports API
  slug: hoshin-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-exports-api-openapi.yml
- filename: hoshin-app-ideas-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Ideas API
  slug: hoshin-app-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-ideas-api-openapi.yml
- filename: hoshin-app-identity-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Identity API
  slug: hoshin-app-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-identity-api-openapi.yml
- filename: hoshin-app-matrices-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Matrices API
  slug: hoshin-app-matrices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-matrices-api-openapi.yml
- filename: hoshin-app-sharing-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Sharing API
  slug: hoshin-app-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-sharing-api-openapi.yml
- filename: hoshin-app-themes-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Themes API
  slug: hoshin-app-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-themes-api-openapi.yml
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
  domain: hoshin.app
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 21:18:14 2027 GMT
  host: hoshin.app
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
name: Hoshin Kanri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hoshin Kanri, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Hoshin Kanri
provider_slug: hoshin-app
slug: hoshin-app-domain-security
source_filename: hoshin-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hoshin.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:18:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hoshin.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hoshin-app/security/hoshin-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Software
- Manufacturing
- Artificial Intelligence
- Strategy
- Hoshin Kanri
---
