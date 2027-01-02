---
api_specs:
- filename: qlik-apps-api-openapi.yml
  format: yaml
  label: Qlik Apps API
  slug: qlik-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik/openapi/qlik-apps-api-openapi.yml
- filename: qlik-evaluation-api-openapi.yml
  format: yaml
  label: Qlik Evaluation API
  slug: qlik-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik/openapi/qlik-evaluation-api-openapi.yml
- filename: qlik-filters-api-openapi.yml
  format: yaml
  label: Qlik Filters API
  slug: qlik-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik/openapi/qlik-filters-api-openapi.yml
- filename: qlik-insight-analyses-api-openapi.yml
  format: yaml
  label: Qlik Insight Analyses API
  slug: qlik-insight-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik/openapi/qlik-insight-analyses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: qlik.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: qlik.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qlik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qlik, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Qlik
provider_slug: qlik
slug: qlik-domain-security
source_filename: qlik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qlik.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: qlik.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qlik/security/qlik-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Security
- Access Control
- Machine Learning
- Artificial Intelligence
---
