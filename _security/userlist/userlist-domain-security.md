---
api_specs:
- filename: userlist-openapi-generated.yml
  format: yaml
  label: Userlist API
  slug: userlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userlist/openapi/_ae-authored/userlist-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: userlist.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb 25 07:44:01 2027 GMT
  host: userlist.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 15:13:31 2027 GMT
  host: push.userlist.com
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
name: Userlist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Userlist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Userlist
provider_slug: userlist
slug: userlist-domain-security
source_filename: userlist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: userlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:44:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: push.userlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 15:13:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: userlist.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/userlist/security/userlist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email Marketing
- Software-as-a-Service
- Automation
- Segmentation
- Webhook
- Company
---
