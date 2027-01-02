---
api_specs:
- filename: simplivity-com-openapi-generated.yml
  format: yaml
  label: HPE OmniStack REST API
  slug: hpe-omnistack-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity-com/openapi/_ae-authored/simplivity-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simplivity.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.simplivity.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SimpliVity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpliVity, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SimpliVity
provider_slug: simplivity-com
slug: simplivity-com-domain-security
source_filename: simplivity-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.simplivity.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: simplivity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplivity-com/security/simplivity-com-domain-security.yml
summary_line: DMARC
tags:
- Company
- Hyperconverged Infrastructure
- Storage
- Backup
- Virtualization
- Data Center
- HPE
---
