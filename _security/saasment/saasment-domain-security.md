---
api_specs:
- filename: saasment-alerts-api-openapi.yml
  format: yaml
  label: Saasment Alerts API
  slug: saasment-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasment/openapi/saasment-alerts-api-openapi.yml
- filename: saasment-compliance-api-openapi.yml
  format: yaml
  label: Saasment Compliance API
  slug: saasment-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasment/openapi/saasment-compliance-api-openapi.yml
- filename: saasment-cost-optimization-api-openapi.yml
  format: yaml
  label: Saasment Cost Optimization API
  slug: saasment-cost-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasment/openapi/saasment-cost-optimization-api-openapi.yml
- filename: saasment-integrations-api-openapi.yml
  format: yaml
  label: Saasment Integrations API
  slug: saasment-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasment/openapi/saasment-integrations-api-openapi.yml
- filename: saasment-misconfigurations-api-openapi.yml
  format: yaml
  label: Saasment Misconfigurations API
  slug: saasment-misconfigurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasment/openapi/saasment-misconfigurations-api-openapi.yml
- filename: saasment-security-posture-api-openapi.yml
  format: yaml
  label: Saasment Security Posture API
  slug: saasment-security-posture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasment/openapi/saasment-security-posture-api-openapi.yml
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
  domain: saasment.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 21:03:57 2027 GMT
  host: www.saasment.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.saasment.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Saasment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saasment, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Saasment
provider_slug: saasment
slug: saasment-domain-security
source_filename: saasment-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.saasment.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 21:03:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.saasment.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: saasment.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saasment/security/saasment-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SaaS Security
- SSPM
- Cloud Security
- Cost Optimization
- Compliance
- Misconfigurations
---
