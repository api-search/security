---
api_specs:
- filename: socialperks-app-ai-api-openapi.yml
  format: yaml
  label: Social Perks AI API
  slug: socialperks-app-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-ai-api-openapi.yml
- filename: socialperks-app-auth-api-openapi.yml
  format: yaml
  label: Social Perks Auth API
  slug: socialperks-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-auth-api-openapi.yml
- filename: socialperks-app-campaigns-api-openapi.yml
  format: yaml
  label: Social Perks Campaigns API
  slug: socialperks-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-campaigns-api-openapi.yml
- filename: socialperks-app-infrastructure-api-openapi.yml
  format: yaml
  label: Social Perks Infrastructure API
  slug: socialperks-app-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-infrastructure-api-openapi.yml
- filename: socialperks-app-reference-api-openapi.yml
  format: yaml
  label: Social Perks Reference API
  slug: socialperks-app-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-reference-api-openapi.yml
- filename: socialperks-app-submissions-api-openapi.yml
  format: yaml
  label: Social Perks Submissions API
  slug: socialperks-app-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-submissions-api-openapi.yml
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
  domain: socialperks.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 22:18:50 2027 GMT
  host: socialperks.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Social Perks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Social Perks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Social Perks
provider_slug: socialperks-app
slug: socialperks-app-domain-security
source_filename: socialperks-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialperks.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: socialperks.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialperks-app/security/socialperks-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing
- Social Media
- Customer Loyalty
- Software-as-a-Service
- San Francisco
---
