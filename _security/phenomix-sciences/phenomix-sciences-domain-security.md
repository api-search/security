---
api_specs:
- filename: phenomix-sciences-account-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Account APIs API
  slug: phenomix-sciences-account-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-account-apis-api-openapi.yml
- filename: phenomix-sciences-admin-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Admin APIs API
  slug: phenomix-sciences-admin-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-admin-apis-api-openapi.yml
- filename: phenomix-sciences-app-config-api-openapi.yml
  format: yaml
  label: Phenomix Sciences App Config API
  slug: phenomix-sciences-app-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-app-config-api-openapi.yml
- filename: phenomix-sciences-auth-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Auth apis API
  slug: phenomix-sciences-auth-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-auth-apis-api-openapi.yml
- filename: phenomix-sciences-check-sample-id-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Check Sample ID API
  slug: phenomix-sciences-check-sample-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-check-sample-id-api-openapi.yml
- filename: phenomix-sciences-external-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences External apis API
  slug: phenomix-sciences-external-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-external-apis-api-openapi.yml
- filename: phenomix-sciences-health-check-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Health check API
  slug: phenomix-sciences-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-health-check-api-openapi.yml
- filename: phenomix-sciences-kpi-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences KPI apis API
  slug: phenomix-sciences-kpi-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-kpi-apis-api-openapi.yml
- filename: phenomix-sciences-patient-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Patient APIs API
  slug: phenomix-sciences-patient-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-patient-apis-api-openapi.yml
- filename: phenomix-sciences-public-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Public APIs API
  slug: phenomix-sciences-public-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-public-apis-api-openapi.yml
- filename: phenomix-sciences-status-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status apis API
  slug: phenomix-sciences-status-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-apis-api-openapi.yml
- filename: phenomix-sciences-status-simulate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status Simulate API
  slug: phenomix-sciences-status-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-simulate-api-openapi.yml
- filename: phenomix-sciences-subdomain-validate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Subdomain Validate API
  slug: phenomix-sciences-subdomain-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-subdomain-validate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phenomixsciences.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 08:29:10 2027 GMT
  host: www.phenomixsciences.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Phenomix Sciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phenomix Sciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Phenomix Sciences
provider_slug: phenomix-sciences
slug: phenomix-sciences-domain-security
source_filename: phenomix-sciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.phenomixsciences.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:29:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: phenomixsciences.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phenomix-sciences/security/phenomix-sciences-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
