---
api_specs:
- filename: postking-app-agent-api-openapi.yml
  format: yaml
  label: PostKing Agent API
  slug: postking-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postking-app/openapi/postking-app-agent-api-openapi.yml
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
  domain: postking.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 15 13:04:19 2027 GMT
  host: postking.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 12:54:20 2027 GMT
  host: try.postking.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PostKing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostKing, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PostKing
provider_slug: postking-app
slug: postking-app-domain-security
source_filename: postking-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postking.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 13:04:19 2027 GMT\n  hsts: false\n- host: try.postking.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:54:20 2027 GMT\n  hsts: false\ndomains:\n- domain: postking.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postking-app/security/postking-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SEO
- Content Automation
- Social Media
- Artificial Intelligence
- Marketing
---
