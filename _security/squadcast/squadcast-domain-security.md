---
api_specs:
- filename: squadcast-authentication-api-openapi.yml
  format: yaml
  label: Squadcast Authentication API
  slug: squadcast-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squadcast/openapi/squadcast-authentication-api-openapi.yml
- filename: squadcast-incidents-api-openapi.yml
  format: yaml
  label: Squadcast Incidents API
  slug: squadcast-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squadcast/openapi/squadcast-incidents-api-openapi.yml
- filename: squadcast-requests-api-openapi.yml
  format: yaml
  label: Squadcast Requests API
  slug: squadcast-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squadcast/openapi/squadcast-requests-api-openapi.yml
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
  domain: squadcast.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: solarwinds.com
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
  - cisco
  - docusign
  - facebook
  - google
  - miro
  - stripe
hosts:
- cert_expires: Mar  8 15:48:06 2027 GMT
  host: www.squadcast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 15:13:47 2027 GMT
  host: developers.incidents.cloud.solarwinds.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 22 10:13:52 2027 GMT
  host: api.squadcast.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Squadcast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Squadcast, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Squadcast
provider_slug: squadcast
slug: squadcast-domain-security
source_filename: squadcast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.squadcast.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.incidents.cloud.solarwinds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.squadcast.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 10:13:52 2027 GMT\n  hsts: null\ndomains:\n- domain: squadcast.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: solarwinds.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/squadcast/security/squadcast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Incident Response
- On-Call Management
- DevOps
- SRE
- Alerting
- Incident Management
---
