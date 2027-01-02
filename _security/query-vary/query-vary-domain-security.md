---
api_specs:
- filename: query-vary-qv1-api-openapi.yml
  format: yaml
  label: Query Vary Qv1 API
  slug: query-vary-qv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/query-vary/openapi/query-vary-qv1-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: queryvary.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: queryvary.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Query Vary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Query Vary, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Query Vary
provider_slug: query-vary
slug: query-vary-domain-security
source_filename: query-vary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: queryvary.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: queryvary.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/query-vary/security/query-vary-domain-security.yml
summary_line: DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Prompt Engineering
- LLM Evaluation
- Developer Tools
---
