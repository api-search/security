---
api_specs:
- filename: farofinance-app-alerts-api-openapi.yml
  format: yaml
  label: Faro Alerts API
  slug: farofinance-app-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-alerts-api-openapi.yml
- filename: farofinance-app-attestations-api-openapi.yml
  format: yaml
  label: Faro Attestations API
  slug: farofinance-app-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-attestations-api-openapi.yml
- filename: farofinance-app-credentials-api-openapi.yml
  format: yaml
  label: Faro Credentials API
  slug: farofinance-app-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-credentials-api-openapi.yml
- filename: farofinance-app-dashboard-api-openapi.yml
  format: yaml
  label: Faro Dashboard API
  slug: farofinance-app-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-dashboard-api-openapi.yml
- filename: farofinance-app-keys-api-openapi.yml
  format: yaml
  label: Faro Keys API
  slug: farofinance-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-keys-api-openapi.yml
- filename: farofinance-app-receipts-api-openapi.yml
  format: yaml
  label: Faro Receipts API
  slug: farofinance-app-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-receipts-api-openapi.yml
- filename: farofinance-app-reports-api-openapi.yml
  format: yaml
  label: Faro Reports API
  slug: farofinance-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-reports-api-openapi.yml
- filename: farofinance-app-suite-api-openapi.yml
  format: yaml
  label: Faro Suite API
  slug: farofinance-app-suite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-suite-api-openapi.yml
- filename: farofinance-app-system-api-openapi.yml
  format: yaml
  label: Faro System API
  slug: farofinance-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-system-api-openapi.yml
- filename: farofinance-app-verify-api-openapi.yml
  format: yaml
  label: Faro Verify API
  slug: farofinance-app-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-verify-api-openapi.yml
- filename: farofinance-app-webhooks-api-openapi.yml
  format: yaml
  label: Faro Webhooks API
  slug: farofinance-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farofinance-app/openapi/farofinance-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - t37m4jt6.up.railway.app.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: farofinance.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 00:32:39 2027 GMT
  host: farofinance.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 20:07:54 2027 GMT
  host: www.farofinance.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 12:31:41 2027 GMT
  host: api.farofinance.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Faro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Faro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Faro
provider_slug: farofinance-app
slug: farofinance-app-domain-security
source_filename: farofinance-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farofinance.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:32:39 2027 GMT\n  hsts: null\n- host: www.farofinance.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 20:07:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.farofinance.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 12:31:41 2027 GMT\n  hsts: null\ndomains:\n- domain: farofinance.app\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - t37m4jt6.up.railway.app.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farofinance-app/security/farofinance-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Security
- Fraud Prevention
- Verification
- Payments
---
