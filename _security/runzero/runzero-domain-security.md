---
api_specs:
- filename: runzero-account-api-openapi.yml
  format: yaml
  label: runZero Account API
  slug: runzero-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-account-api-openapi.yml
- filename: runzero-cisco-sntc-api-openapi.yml
  format: yaml
  label: runZero Cisco SNTC API
  slug: runzero-cisco-sntc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-cisco-sntc-api-openapi.yml
- filename: runzero-export-api-openapi.yml
  format: yaml
  label: runZero Export API
  slug: runzero-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-export-api-openapi.yml
- filename: runzero-import-api-openapi.yml
  format: yaml
  label: runZero Import API
  slug: runzero-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-import-api-openapi.yml
- filename: runzero-organization-api-openapi.yml
  format: yaml
  label: runZero Organization API
  slug: runzero-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-organization-api-openapi.yml
- filename: runzero-public-api-openapi.yml
  format: yaml
  label: runZero Public API
  slug: runzero-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-public-api-openapi.yml
- filename: runzero-servicenow-api-openapi.yml
  format: yaml
  label: runZero Service Now API
  slug: runzero-servicenow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-servicenow-api-openapi.yml
- filename: runzero-splunk-api-openapi.yml
  format: yaml
  label: runZero Splunk API
  slug: runzero-splunk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-splunk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: runzero.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 26 16:01:00 2027 GMT
  host: www.runzero.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: runZero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for runZero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: runZero
provider_slug: runzero
slug: runzero-domain-security
source_filename: runzero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.runzero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:01:00 2027 GMT\n  hsts: false\ndomains:\n- domain: runzero.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runzero/security/runzero-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Exposure Management
- Asset Fingerprinting
- IT Security
- OT Security
- IoT Security
- Compliance
- Vulnerability Management
---
