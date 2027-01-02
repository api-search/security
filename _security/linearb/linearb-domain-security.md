---
api_specs:
- filename: linearb-deployments-api-openapi.yml
  format: yaml
  label: LinearB Deployments API
  slug: linearb-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linearb/openapi/linearb-deployments-api-openapi.yml
- filename: linearb-incidents-api-openapi.yml
  format: yaml
  label: LinearB Incidents API
  slug: linearb-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linearb/openapi/linearb-incidents-api-openapi.yml
- filename: linearb-measurements-api-openapi.yml
  format: yaml
  label: LinearB Measurements API
  slug: linearb-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linearb/openapi/linearb-measurements-api-openapi.yml
- filename: linearb-services-api-openapi.yml
  format: yaml
  label: LinearB Services API
  slug: linearb-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linearb/openapi/linearb-services-api-openapi.yml
- filename: linearb-teams-api-openapi.yml
  format: yaml
  label: LinearB Teams API
  slug: linearb-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linearb/openapi/linearb-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: linearb.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Jan 21 20:45:43 2027 GMT
  host: linearb.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 00:38:18 2027 GMT
  host: docs.linearb.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: public-api.linearb.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LinearB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinearB, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LinearB
provider_slug: linearb
slug: linearb-domain-security
source_filename: linearb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linearb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:45:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.linearb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:38:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: public-api.linearb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: linearb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linearb/security/linearb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Engineering Analytics
- SEI
- Developer Productivity
- DORA Metrics
- DevOps
---
