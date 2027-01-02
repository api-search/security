---
api_specs:
- filename: flowleap-co-openapi-generated.yml
  format: yaml
  label: FlowLeap API
  slug: flowleap-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowleap-co/openapi/_ae-authored/flowleap-co-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flowleap.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 11:36:01 2027 GMT
  host: flowleap.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 06:53:39 2027 GMT
  host: www.flowleap.co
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
name: FlowLeap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlowLeap, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FlowLeap
provider_slug: flowleap-co
slug: flowleap-co-domain-security
source_filename: flowleap-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowleap.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.flowleap.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:53:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flowleap.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowleap-co/security/flowleap-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Patents
- Artificial Intelligence
- Workspace
- Research
- Drafting
---
