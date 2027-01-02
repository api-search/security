---
api_specs:
- filename: associated-press-account-api-openapi.yml
  format: yaml
  label: Associated Press Account API
  slug: associated-press-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/associated-press/openapi/associated-press-account-api-openapi.yml
- filename: associated-press-content-api-openapi.yml
  format: yaml
  label: Associated Press Content API
  slug: associated-press-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/associated-press/openapi/associated-press-content-api-openapi.yml
- filename: associated-press-monitors-and-alerts-api-openapi.yml
  format: yaml
  label: Associated Press Monitors and Alerts API
  slug: associated-press-monitors-and-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/associated-press/openapi/associated-press-monitors-and-alerts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ap.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - openai
hosts:
- cert_expires: Mar  1 14:11:33 2027 GMT
  host: www.ap.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: developer.ap.org
  hsts: false
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 21 13:34:42 2027 GMT
  host: api.ap.org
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
name: Associated Press Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Associated Press, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Associated Press
provider_slug: associated-press
slug: associated-press-domain-security
source_filename: associated-press-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ap.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:11:33 2027 GMT\n  hsts: false\n- host: developer.ap.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\n- host: api.ap.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 13:34:42 2027 GMT\n  hsts: null\ndomains:\n- domain: ap.org\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/associated-press/security/associated-press-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Elections
- Journalism
- Media
- News
- Content
---
