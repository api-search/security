---
api_specs:
- filename: farmos-assets-api-openapi.yml
  format: yaml
  label: farmOS Assets API
  slug: farmos-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmos/openapi/farmos-assets-api-openapi.yml
- filename: farmos-logs-api-openapi.yml
  format: yaml
  label: farmOS Logs API
  slug: farmos-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmos/openapi/farmos-logs-api-openapi.yml
- filename: farmos-plans-api-openapi.yml
  format: yaml
  label: farmOS Plans API
  slug: farmos-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmos/openapi/farmos-plans-api-openapi.yml
- filename: farmos-quantities-api-openapi.yml
  format: yaml
  label: farmOS Quantities API
  slug: farmos-quantities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmos/openapi/farmos-quantities-api-openapi.yml
- filename: farmos-server-info-api-openapi.yml
  format: yaml
  label: farmOS Server Info API
  slug: farmos-server-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmos/openapi/farmos-server-info-api-openapi.yml
- filename: farmos-taxonomy-api-openapi.yml
  format: yaml
  label: farmOS Taxonomy API
  slug: farmos-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmos/openapi/farmos-taxonomy-api-openapi.yml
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
  domain: farmos.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 18:13:57 2027 GMT
  host: farmos.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: farmOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for farmOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: farmOS
provider_slug: farmos
slug: farmos-domain-security
source_filename: farmos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farmos.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 18:13:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: farmos.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmos/security/farmos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Farm Management
- Open Source
- JSON:API
- Recordkeeping
- Self-Hosted
- Drupal
---
