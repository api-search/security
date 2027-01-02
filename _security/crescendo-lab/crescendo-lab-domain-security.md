---
api_specs:
- filename: crescendo-lab-broadcast-api-openapi.yml
  format: yaml
  label: Crescendo Lab Broadcast API
  slug: crescendo-lab-broadcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo-lab/openapi/crescendo-lab-broadcast-api-openapi.yml
- filename: crescendo-lab-contacts-api-openapi.yml
  format: yaml
  label: Crescendo Lab Contacts API
  slug: crescendo-lab-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo-lab/openapi/crescendo-lab-contacts-api-openapi.yml
- filename: crescendo-lab-sms-api-openapi.yml
  format: yaml
  label: Crescendo Lab SMS API
  slug: crescendo-lab-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo-lab/openapi/crescendo-lab-sms-api-openapi.yml
- filename: crescendo-lab-teams-api-openapi.yml
  format: yaml
  label: Crescendo Lab Teams API
  slug: crescendo-lab-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo-lab/openapi/crescendo-lab-teams-api-openapi.yml
- filename: crescendo-lab-maac-go-api-api-openapi.yml
  format: yaml
  label: Crescendo Lab MAAC Go API
  slug: crescendo-lab-maac-go-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo-lab/openapi/crescendo-lab-maac-go-api-api-openapi.yml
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
  domain: cresclab.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 08:29:35 2027 GMT
  host: cresclab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:25:14 2027 GMT
  host: sms.cresclab.com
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
name: Crescendo Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crescendo Lab, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crescendo Lab
provider_slug: crescendo-lab
slug: crescendo-lab-domain-security
source_filename: crescendo-lab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cresclab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:29:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sms.cresclab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:25:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cresclab.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crescendo-lab/security/crescendo-lab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SMS
- Messaging
- Marketing Automation
- Customer Engagement
- Taiwan
- Omnichannel
- MCP
---
