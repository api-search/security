---
api_specs:
- filename: pixlee-content-api-openapi.yml
  format: yaml
  label: Pixlee Content API
  slug: pixlee-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixlee/openapi/pixlee-content-api-openapi.yml
- filename: pixlee-albums-api-openapi.yml
  format: yaml
  label: Pixlee Albums API
  slug: pixlee-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixlee/openapi/pixlee-albums-api-openapi.yml
- filename: pixlee-media-api-openapi.yml
  format: yaml
  label: Pixlee Media API
  slug: pixlee-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixlee/openapi/pixlee-media-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emplifi.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pixlee.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
hosts:
- cert_expires: Jan 24 02:10:15 2027 GMT
  host: emplifi.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 22:19:16 2027 GMT
  host: developers.pixlee.com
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
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: distillery.pixlee.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pixlee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixlee, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pixlee
provider_slug: pixlee
slug: pixlee-domain-security
source_filename: pixlee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emplifi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:10:15 2027 GMT\n  hsts: false\n- host: developers.pixlee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:19:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: distillery.pixlee.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: emplifi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pixlee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixlee/security/pixlee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- User Generated Content
- Social Commerce
- Visual Marketing
- Content
- Media
- E-Commerce
- Widgets
- Emplifi
---
