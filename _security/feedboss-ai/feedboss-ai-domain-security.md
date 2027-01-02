---
api_specs:
- filename: feedboss-ai-openapi-generated.yml
  format: yaml
  label: FeedBoss API
  slug: feedboss-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedboss-ai/openapi/_ae-authored/feedboss-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: feedboss.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 23 05:42:09 2027 GMT
  host: feedboss.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 12:36:17 2027 GMT
  host: www.feedboss.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 09:08:23 2027 GMT
  host: server.feedboss.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FeedBoss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeedBoss, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FeedBoss
provider_slug: feedboss-ai
slug: feedboss-ai-domain-security
source_filename: feedboss-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedboss.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:42:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.feedboss.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:36:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: server.feedboss.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:08:23 2027 GMT\n  hsts: false\ndomains:\n- domain: feedboss.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedboss-ai/security/feedboss-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Marketing
- Content Automation
- LinkedIn
---
