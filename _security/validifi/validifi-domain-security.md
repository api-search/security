---
api_specs:
- filename: validifi-connect-api-openapi.yml
  format: yaml
  label: ValidiFI CONNECT API
  slug: validifi-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-connect-api-openapi.yml
- filename: validifi-customer-api-openapi.yml
  format: yaml
  label: ValidiFI Customer API
  slug: validifi-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-customer-api-openapi.yml
- filename: validifi-getting-started-api-openapi.yml
  format: yaml
  label: ValidiFI Getting Started API
  slug: validifi-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-getting-started-api-openapi.yml
- filename: validifi-insights-api-openapi.yml
  format: yaml
  label: ValidiFI INSIGHTS API
  slug: validifi-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-insights-api-openapi.yml
- filename: validifi-reports-api-openapi.yml
  format: yaml
  label: ValidiFI Reports API
  slug: validifi-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-reports-api-openapi.yml
- filename: validifi-riskservices-api-openapi.yml
  format: yaml
  label: ValidiFI Risk Services API
  slug: validifi-riskservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-riskservices-api-openapi.yml
- filename: validifi-vconnect-api-openapi.yml
  format: yaml
  label: ValidiFI V Connect API
  slug: validifi-vconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-vconnect-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: validifi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 19:08:28 2027 GMT
  host: validifi.com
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
name: ValidiFI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ValidiFI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ValidiFI
provider_slug: validifi
slug: validifi-domain-security
source_filename: validifi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: validifi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:08:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: validifi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/validifi/security/validifi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Fintech
- Bank Account Verification
- Fraud Prevention
- Payments
- Alternative Data
- Risk Management
---
