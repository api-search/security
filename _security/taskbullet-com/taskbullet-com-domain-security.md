---
api_specs:
- filename: taskbullet-com-actions-api-openapi.yml
  format: yaml
  label: taskbullet-com Actions API
  slug: taskbullet-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-actions-api-openapi.yml
- filename: taskbullet-com-balance-api-openapi.yml
  format: yaml
  label: taskbullet-com Balance API
  slug: taskbullet-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-balance-api-openapi.yml
- filename: taskbullet-com-delegate-api-openapi.yml
  format: yaml
  label: taskbullet-com Delegate API
  slug: taskbullet-com-delegate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-delegate-api-openapi.yml
- filename: taskbullet-com-tasks-api-openapi.yml
  format: yaml
  label: taskbullet-com Tasks API
  slug: taskbullet-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: taskbullet.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  4 12:06:59 2027 GMT
  host: taskbullet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: taskbullet-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for taskbullet-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: taskbullet-com
provider_slug: taskbullet-com
slug: taskbullet-com-domain-security
source_filename: taskbullet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskbullet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:06:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: taskbullet.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskbullet-com/security/taskbullet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Virtual Assistant
- Software-as-a-Service
- US Business
- Productivity
---
