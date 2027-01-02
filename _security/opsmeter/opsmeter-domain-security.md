---
api_specs:
- filename: opsmeter-openapi-generated.yml
  format: yaml
  label: Opsmeter.io API
  slug: opsmeter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmeter/openapi/_ae-authored/opsmeter-openapi-generated.yml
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
  domain: opsmeter.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: opsmeter.io
  https: false
  https_record:
    present: false
- host: api.opsmeter.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Opsmeter.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opsmeter.io, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Opsmeter.io
provider_slug: opsmeter
slug: opsmeter-domain-security
source_filename: opsmeter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opsmeter.io\n  https_record:\n    present: false\n  https: false\n- host: api.opsmeter.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: opsmeter.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opsmeter/security/opsmeter-domain-security.yml
summary_line: DMARC
tags:
- Company
- Artificial Intelligence
- Cost Management
- Monitoring
- Observability
---
