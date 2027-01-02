---
api_specs:
- filename: apiosk-com-ask-api-openapi.yml
  format: yaml
  label: Apiosk Ask API
  slug: apiosk-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-ask-api-openapi.yml
- filename: apiosk-com-asks-api-openapi.yml
  format: yaml
  label: Apiosk Asks API
  slug: apiosk-com-asks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-asks-api-openapi.yml
- filename: apiosk-com-balance-api-openapi.yml
  format: yaml
  label: Apiosk Balance API
  slug: apiosk-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-balance-api-openapi.yml
- filename: apiosk-com-capabilities-api-openapi.yml
  format: yaml
  label: Apiosk Capabilities API
  slug: apiosk-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-capabilities-api-openapi.yml
- filename: apiosk-com-execute-api-openapi.yml
  format: yaml
  label: Apiosk Execute API
  slug: apiosk-com-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-execute-api-openapi.yml
- filename: apiosk-com-health-api-openapi.yml
  format: yaml
  label: Apiosk Health API
  slug: apiosk-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-health-api-openapi.yml
- filename: apiosk-com-runs-api-openapi.yml
  format: yaml
  label: Apiosk Runs API
  slug: apiosk-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-runs-api-openapi.yml
- filename: apiosk-com-source-readiness-api-openapi.yml
  format: yaml
  label: Apiosk Source Readiness API
  slug: apiosk-com-source-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-source-readiness-api-openapi.yml
- filename: apiosk-com-sources-api-openapi.yml
  format: yaml
  label: Apiosk Sources API
  slug: apiosk-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-sources-api-openapi.yml
- filename: apiosk-com-usage-api-openapi.yml
  format: yaml
  label: Apiosk Usage API
  slug: apiosk-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiosk-com/openapi/apiosk-com-usage-api-openapi.yml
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
  domain: apiosk.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 21 08:25:56 2027 GMT
  host: apiosk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 11:34:59 2027 GMT
  host: docs.apiosk.com
  hsts: true
  hsts_max_age: 63072000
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
- host: gateway.apiosk.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apiosk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apiosk, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Apiosk
provider_slug: apiosk-com
slug: apiosk-com-domain-security
source_filename: apiosk-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiosk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:25:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.apiosk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:34:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gateway.apiosk.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: apiosk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiosk-com/security/apiosk-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Compliance
- Verification
- Sanctions
- Monitoring
- Company
---
