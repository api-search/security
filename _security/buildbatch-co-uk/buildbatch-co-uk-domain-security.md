---
api_specs:
- filename: buildbatch-co-uk-ask-json-api-openapi.yml
  format: yaml
  label: BuildBatch Ask.json API
  slug: buildbatch-co-uk-ask-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildbatch-co-uk/openapi/buildbatch-co-uk-ask-json-api-openapi.yml
- filename: buildbatch-co-uk-plan-json-api-openapi.yml
  format: yaml
  label: BuildBatch Plan.json API
  slug: buildbatch-co-uk-plan-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildbatch-co-uk/openapi/buildbatch-co-uk-plan-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: buildbatch.co.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 11:05:35 2027 GMT
  host: buildbatch.co.uk
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuildBatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuildBatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BuildBatch
provider_slug: buildbatch-co-uk
slug: buildbatch-co-uk-domain-security
source_filename: buildbatch-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildbatch.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:05:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: buildbatch.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildbatch-co-uk/security/buildbatch-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Home Improvement
- DIY
- Materials Calculator
- United Kingdom
- Construction
---
