---
api_specs:
- filename: kaitoi-io-account-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Account API
  slug: kaitoi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-account-api-openapi.yml
- filename: kaitoi-io-files-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Files API
  slug: kaitoi-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-files-api-openapi.yml
- filename: kaitoi-io-node-types-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Node Types API
  slug: kaitoi-io-node-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-node-types-api-openapi.yml
- filename: kaitoi-io-projects-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Projects API
  slug: kaitoi-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-projects-api-openapi.yml
- filename: kaitoi-io-runs-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Runs API
  slug: kaitoi-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-runs-api-openapi.yml
- filename: kaitoi-io-storyboards-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Storyboards API
  slug: kaitoi-io-storyboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-storyboards-api-openapi.yml
- filename: kaitoi-io-templates-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Templates API
  slug: kaitoi-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-templates-api-openapi.yml
- filename: kaitoi-io-timelines-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Timelines API
  slug: kaitoi-io-timelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-timelines-api-openapi.yml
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
  domain: kaitoi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: kaitoi.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.studio.kaitoi.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kaitoi Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaitoi Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kaitoi Labs
provider_slug: kaitoi-io
slug: kaitoi-io-domain-security
source_filename: kaitoi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaitoi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: false\n- host: api.studio.kaitoi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kaitoi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaitoi-io/security/kaitoi-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Production
- Creative Platform
- Studio workspace
- Core API
- Advertising tools
- Integration
---
