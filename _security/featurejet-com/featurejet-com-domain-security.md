---
api_specs:
- filename: featurejet-com-openapi-generated.yml
  format: yaml
  label: FeatureJet API
  slug: featurejet-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featurejet-com/openapi/_ae-authored/featurejet-com-openapi-generated.yml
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
  domain: featurejet.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 10:27:54 2027 GMT
  host: featurejet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 09:27:09 2027 GMT
  host: api.featurejet.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FeatureJet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeatureJet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FeatureJet
provider_slug: featurejet-com
slug: featurejet-com-domain-security
source_filename: featurejet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: featurejet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:27:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.featurejet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:27:09 2027 GMT\n  hsts: null\ndomains:\n- domain: featurejet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/featurejet-com/security/featurejet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Feedback board
- AI Agents
- Roadmaps
- Software-as-a-Service
---
