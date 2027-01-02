---
api_specs:
- filename: rebase-energy-account-api-openapi.yml
  format: yaml
  label: Rebase Energy Account API
  slug: rebase-energy-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-account-api-openapi.yml
- filename: rebase-energy-data-api-openapi.yml
  format: yaml
  label: Rebase Energy Data API
  slug: rebase-energy-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-data-api-openapi.yml
- filename: rebase-energy-describe-api-openapi.yml
  format: yaml
  label: Rebase Energy Describe API
  slug: rebase-energy-describe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-describe-api-openapi.yml
- filename: rebase-energy-discover-api-openapi.yml
  format: yaml
  label: Rebase Energy Discover API
  slug: rebase-energy-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-discover-api-openapi.yml
- filename: rebase-energy-expectations-api-openapi.yml
  format: yaml
  label: Rebase Energy Expectations API
  slug: rebase-energy-expectations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-expectations-api-openapi.yml
- filename: rebase-energy-integration-api-openapi.yml
  format: yaml
  label: Rebase Energy Integration API
  slug: rebase-energy-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-integration-api-openapi.yml
- filename: rebase-energy-misc-api-openapi.yml
  format: yaml
  label: Rebase Energy Misc API
  slug: rebase-energy-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-misc-api-openapi.yml
- filename: rebase-energy-model-api-openapi.yml
  format: yaml
  label: Rebase Energy Model API
  slug: rebase-energy-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-model-api-openapi.yml
- filename: rebase-energy-point-api-openapi.yml
  format: yaml
  label: Rebase Energy Point API
  slug: rebase-energy-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-point-api-openapi.yml
- filename: rebase-energy-read-api-openapi.yml
  format: yaml
  label: Rebase Energy Read API
  slug: rebase-energy-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-read-api-openapi.yml
- filename: rebase-energy-site-api-openapi.yml
  format: yaml
  label: Rebase Energy Site API
  slug: rebase-energy-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-site-api-openapi.yml
- filename: rebase-energy-usage-api-openapi.yml
  format: yaml
  label: Rebase Energy Usage API
  slug: rebase-energy-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-usage-api-openapi.yml
- filename: rebase-energy-user-api-openapi.yml
  format: yaml
  label: Rebase Energy User API
  slug: rebase-energy-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebase-energy/openapi/rebase-energy-user-api-openapi.yml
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
  domain: rebase.energy
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb 19 04:09:46 2027 GMT
  host: grid.rebase.energy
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
name: Rebase Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rebase Energy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rebase Energy
provider_slug: rebase-energy
slug: rebase-energy-domain-security
source_filename: rebase-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grid.rebase.energy\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 04:09:46 2027 GMT\n  hsts: false\ndomains:\n- domain: rebase.energy\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rebase-energy/security/rebase-energy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Electricity
- Data
- Open Source
---
