---
api_specs:
- filename: levelblue-alarms-api-openapi.yml
  format: yaml
  label: LevelBlue Alarms API
  slug: levelblue-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levelblue/openapi/levelblue-alarms-api-openapi.yml
- filename: levelblue-events-api-openapi.yml
  format: yaml
  label: LevelBlue Events API
  slug: levelblue-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levelblue/openapi/levelblue-events-api-openapi.yml
- filename: levelblue-oauth-api-openapi.yml
  format: yaml
  label: LevelBlue O Auth API
  slug: levelblue-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levelblue/openapi/levelblue-oauth-api-openapi.yml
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
  domain: levelblue.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alienvault.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
hosts:
- cert_expires: Feb 27 19:25:31 2027 GMT
  host: www.levelblue.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  3 14:33:26 2027 GMT
  host: otx.alienvault.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 09:02:31 2027 GMT
  host: docs.levelblue.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LevelBlue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LevelBlue, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LevelBlue
provider_slug: levelblue
slug: levelblue-domain-security
source_filename: levelblue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.levelblue.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:25:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: otx.alienvault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 14:33:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.levelblue.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:02:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: levelblue.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: alienvault.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/levelblue/security/levelblue-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise
- Cybersecurity
- Security
- Threat Intelligence
- Managed Security
- SIEM
- Threat Detection
- Incident Response
- Compliance
---
