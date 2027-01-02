---
api_specs:
- filename: infracost-breakdown-api-openapi.yml
  format: yaml
  label: Infracost Breakdown API
  slug: infracost-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infracost/openapi/infracost-breakdown-api-openapi.yml
- filename: infracost-diff-api-openapi.yml
  format: yaml
  label: Infracost Diff API
  slug: infracost-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infracost/openapi/infracost-diff-api-openapi.yml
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
  domain: infracost.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 25 14:16:45 2027 GMT
  host: www.infracost.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 13:42:00 2027 GMT
  host: pricing.api.infracost.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Infracost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infracost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Infracost
provider_slug: infracost
slug: infracost-domain-security
source_filename: infracost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infracost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 14:16:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pricing.api.infracost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 13:42:00 2027 GMT\n  hsts: null\ndomains:\n- domain: infracost.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infracost/security/infracost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Cost
- FinOps
- Infrastructure
- Terraform
---
