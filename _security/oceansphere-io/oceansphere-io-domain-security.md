---
api_specs:
- filename: oceansphere-io-equipment-api-openapi.yml
  format: yaml
  label: OceanSphere Equipment API
  slug: oceansphere-io-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oceansphere-io/openapi/oceansphere-io-equipment-api-openapi.yml
- filename: oceansphere-io-quote-requests-api-openapi.yml
  format: yaml
  label: OceanSphere Quote Requests API
  slug: oceansphere-io-quote-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oceansphere-io/openapi/oceansphere-io-quote-requests-api-openapi.yml
- filename: oceansphere-io-services-api-openapi.yml
  format: yaml
  label: OceanSphere Services API
  slug: oceansphere-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oceansphere-io/openapi/oceansphere-io-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oceansphere.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 15:07:11 2027 GMT
  host: oceansphere.io
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OceanSphere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OceanSphere, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OceanSphere
provider_slug: oceansphere-io
slug: oceansphere-io-domain-security
source_filename: oceansphere-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oceansphere.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: oceansphere.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oceansphere-io/security/oceansphere-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Maritime
- Shipping
- Spare Parts
- Marine Equipment
- MCP
- Open Data
---
