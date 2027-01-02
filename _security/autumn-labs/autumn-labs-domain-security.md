---
api_specs:
- filename: autumn-labs-metrics-api-openapi.yml
  format: yaml
  label: Autumn Labs Metrics API
  slug: autumn-labs-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-metrics-api-openapi.yml
- filename: autumn-labs-sites-api-openapi.yml
  format: yaml
  label: Autumn Labs Sites API
  slug: autumn-labs-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-sites-api-openapi.yml
- filename: autumn-labs-station-api-openapi.yml
  format: yaml
  label: Autumn Labs Station API
  slug: autumn-labs-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-station-api-openapi.yml
- filename: autumn-labs-units-api-openapi.yml
  format: yaml
  label: Autumn Labs Units API
  slug: autumn-labs-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-units-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: autumnlabs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  7 17:13:28 2027 GMT
  host: www.autumnlabs.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:54:06 2027 GMT
  host: autumnlabs.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 18:14:32 2027 GMT
  host: api.autumnlabs.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Autumn Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autumn Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Autumn Labs
provider_slug: autumn-labs
slug: autumn-labs-domain-security
source_filename: autumn-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.autumnlabs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:13:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: autumnlabs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:54:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.autumnlabs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:14:32 2027 GMT\n  hsts: null\ndomains:\n- domain: autumnlabs.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autumn-labs/security/autumn-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Manufacturing
- Industrial IoT
- Factory Analytics
- Statistical Process Control
- Manufacturing Execution
- Robotics
- Artificial Intelligence
---
