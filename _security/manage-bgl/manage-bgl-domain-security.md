---
api_specs:
- filename: manage-bgl-authentication-api-openapi.yml
  format: yaml
  label: Manage BGL Authentication API
  slug: manage-bgl-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manage-bgl/openapi/manage-bgl-authentication-api-openapi.yml
- filename: manage-bgl-logs-api-openapi.yml
  format: yaml
  label: Manage BGL Logs API
  slug: manage-bgl-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manage-bgl/openapi/manage-bgl-logs-api-openapi.yml
- filename: manage-bgl-predictions-api-openapi.yml
  format: yaml
  label: Manage BGL Predictions API
  slug: manage-bgl-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manage-bgl/openapi/manage-bgl-predictions-api-openapi.yml
- filename: manage-bgl-settings-api-openapi.yml
  format: yaml
  label: Manage BGL Settings API
  slug: manage-bgl-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manage-bgl/openapi/manage-bgl-settings-api-openapi.yml
- filename: manage-bgl-system-api-openapi.yml
  format: yaml
  label: Manage BGL System API
  slug: manage-bgl-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manage-bgl/openapi/manage-bgl-system-api-openapi.yml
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
  domain: jadediabetes.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: jadediabetes.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: app.jadediabetes.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Manage BGL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manage BGL, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Manage BGL
provider_slug: manage-bgl
slug: manage-bgl-domain-security
source_filename: manage-bgl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jadediabetes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\n- host: app.jadediabetes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jadediabetes.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manage-bgl/security/manage-bgl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Diabetes
- Health
- Healthcare
- Digital Health
- Insulin
- Blood Glucose
- Remote Patient Monitoring
- Telehealth
- REST API
---
