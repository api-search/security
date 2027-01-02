---
api_specs:
- filename: singularity-energy-emissions-api-openapi.yml
  format: yaml
  label: Singularity Emissions API
  slug: singularity-energy-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-energy/openapi/singularity-energy-emissions-api-openapi.yml
- filename: singularity-energy-events-api-openapi.yml
  format: yaml
  label: Singularity Events API
  slug: singularity-energy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-energy/openapi/singularity-energy-events-api-openapi.yml
- filename: singularity-energy-interchange-api-openapi.yml
  format: yaml
  label: Singularity Interchange API
  slug: singularity-energy-interchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singularity-energy/openapi/singularity-energy-interchange-api-openapi.yml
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
  domain: singularity.energy
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: www.singularity.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 13:21:39 2027 GMT
  host: docs.singularity.energy
  hsts: null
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
- cert_expires: Jun 28 07:47:17 2027 GMT
  host: api.singularity.energy
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Singularity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Singularity, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Singularity
provider_slug: singularity-energy
slug: singularity-energy-domain-security
source_filename: singularity-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.singularity.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.singularity.energy\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:21:39 2027 GMT\n  hsts: null\n- host: api.singularity.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 07:47:17 2027 GMT\n  hsts: null\ndomains:\n- domain: singularity.energy\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/singularity-energy/security/singularity-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Carbon Emissions
- Grid
- Sustainability
- Carbon Intensity
---
