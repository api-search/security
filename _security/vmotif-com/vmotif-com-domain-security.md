---
api_specs:
- filename: vmotif-com-catalog-api-openapi.yml
  format: yaml
  label: Vmotif Catalog API
  slug: vmotif-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-catalog-api-openapi.yml
- filename: vmotif-com-generations-api-openapi.yml
  format: yaml
  label: Vmotif Generations API
  slug: vmotif-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-generations-api-openapi.yml
- filename: vmotif-com-images-api-openapi.yml
  format: yaml
  label: Vmotif Images API
  slug: vmotif-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-images-api-openapi.yml
- filename: vmotif-com-workflows-api-openapi.yml
  format: yaml
  label: Vmotif Workflows API
  slug: vmotif-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vmotif.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 03:10:30 2027 GMT
  host: vmotif.com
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
name: Vmotif Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vmotif, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vmotif
provider_slug: vmotif-com
slug: vmotif-com-domain-security
source_filename: vmotif-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vmotif.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:10:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vmotif.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vmotif-com/security/vmotif-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- UI Generation
- Brand Assets
---
