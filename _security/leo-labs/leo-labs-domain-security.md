---
api_specs:
- filename: leo-labs-catalog-api-openapi.yml
  format: yaml
  label: LeoLabs Catalog API
  slug: leo-labs-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leo-labs/openapi/leo-labs-catalog-api-openapi.yml
- filename: leo-labs-instruments-api-openapi.yml
  format: yaml
  label: LeoLabs Instruments API
  slug: leo-labs-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leo-labs/openapi/leo-labs-instruments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leolabs.space
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 15 13:26:04 2027 GMT
  host: www.leolabs.space
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 04:44:28 2027 GMT
  host: api.leolabs.space
  hsts: true
  hsts_max_age: 315360000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LeoLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeoLabs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LeoLabs
provider_slug: leo-labs
slug: leo-labs-domain-security
source_filename: leo-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leolabs.space\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 13:26:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.leolabs.space\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 04:44:28 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\ndomains:\n- domain: leolabs.space\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leo-labs/security/leo-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Space
- Satellite
- Space Situational Awareness
- Space Traffic Management
- Orbital Data
- Radar
- Aerospace
- Defense
- Geospatial
---
