---
api_specs:
- filename: kylon-io-catalog-api-openapi.yml
  format: yaml
  label: Kylon Catalog API
  slug: kylon-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-catalog-api-openapi.yml
- filename: kylon-io-connections-api-openapi.yml
  format: yaml
  label: Kylon Connections API
  slug: kylon-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-connections-api-openapi.yml
- filename: kylon-io-demo-api-openapi.yml
  format: yaml
  label: Kylon Demo API
  slug: kylon-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-demo-api-openapi.yml
- filename: kylon-io-execution-api-openapi.yml
  format: yaml
  label: Kylon Execution API
  slug: kylon-io-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-execution-api-openapi.yml
- filename: kylon-io-help-center-api-openapi.yml
  format: yaml
  label: Kylon Help Center API
  slug: kylon-io-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-help-center-api-openapi.yml
- filename: kylon-io-toolkits-api-openapi.yml
  format: yaml
  label: Kylon Toolkits API
  slug: kylon-io-toolkits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-toolkits-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kylon.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Jan 25 01:02:47 2027 GMT
  host: kylon.io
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
name: Kylon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kylon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kylon
provider_slug: kylon-io
slug: kylon-io-domain-security
source_filename: kylon-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kylon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kylon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kylon-io/security/kylon-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Collaboration
- Productivity
- Software-as-a-Service
---
