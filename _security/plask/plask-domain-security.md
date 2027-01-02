---
api_specs:
- filename: plask-health-api-openapi.yml
  format: yaml
  label: Plask Health API
  slug: plask-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-health-api-openapi.yml
- filename: plask-internal-api-openapi.yml
  format: yaml
  label: Plask Internal API
  slug: plask-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-internal-api-openapi.yml
- filename: plask-jobs-api-openapi.yml
  format: yaml
  label: Plask Jobs API
  slug: plask-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-jobs-api-openapi.yml
- filename: plask-keys-api-openapi.yml
  format: yaml
  label: Plask Keys API
  slug: plask-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-keys-api-openapi.yml
- filename: plask-me-api-openapi.yml
  format: yaml
  label: Plask Me API
  slug: plask-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-me-api-openapi.yml
- filename: plask-realtime-api-openapi.yml
  format: yaml
  label: Plask Realtime API
  slug: plask-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-realtime-api-openapi.yml
- filename: plask-uploads-api-openapi.yml
  format: yaml
  label: Plask Uploads API
  slug: plask-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-uploads-api-openapi.yml
- filename: plask-usage-api-openapi.yml
  format: yaml
  label: Plask Usage API
  slug: plask-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plask.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 00:19:45 2027 GMT
  host: plask.ai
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
name: Plask Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plask, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Plask
provider_slug: plask
slug: plask-domain-security
source_filename: plask-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plask.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plask.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plask/security/plask-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Motion Capture
- 3DAnimation
- Video Processing
---
