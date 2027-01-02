---
api_specs:
- filename: mostlyright-md-guides-openapi-generated.yml
  format: yaml
  label: Mostly Right guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostlyright-md/openapi/_ae-authored/mostlyright-md-guides-openapi-generated.yml
- filename: mostlyright-md-reference-openapi-generated.yml
  format: yaml
  label: Mostly Right Overview API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostlyright-md/openapi/_ae-authored/mostlyright-md-reference-openapi-generated.yml
- filename: mostlyright-md-start-openapi-generated.yml
  format: yaml
  label: Mostly Right start API
  slug: start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostlyright-md/openapi/_ae-authored/mostlyright-md-start-openapi-generated.yml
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
  domain: mostlyright.md
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 10:13:17 2027 GMT
  host: mostlyright.md
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 10:13:17 2027 GMT
  host: api.mostlyright.md
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mostly Right Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mostly Right, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mostly Right
provider_slug: mostlyright-md
slug: mostlyright-md-domain-security
source_filename: mostlyright-md-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mostlyright.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:13:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mostlyright.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:13:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mostlyright.md\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mostlyright-md/security/mostlyright-md-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Finance
- Artificial Intelligence
- Datasets
- Investment
---
