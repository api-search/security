---
api_specs:
- filename: colossyan-avatars-api-openapi.yml
  format: yaml
  label: Colossyan Avatars API
  slug: colossyan-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colossyan/openapi/colossyan-avatars-api-openapi.yml
- filename: colossyan-experimental-api-openapi.yml
  format: yaml
  label: Colossyan Experimental API
  slug: colossyan-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colossyan/openapi/colossyan-experimental-api-openapi.yml
- filename: colossyan-generated-videos-api-openapi.yml
  format: yaml
  label: Colossyan Generated Videos API
  slug: colossyan-generated-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colossyan/openapi/colossyan-generated-videos-api-openapi.yml
- filename: colossyan-video-generation-api-openapi.yml
  format: yaml
  label: Colossyan Video Generation API
  slug: colossyan-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colossyan/openapi/colossyan-video-generation-api-openapi.yml
- filename: colossyan-voices-api-openapi.yml
  format: yaml
  label: Colossyan Voices API
  slug: colossyan-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colossyan/openapi/colossyan-voices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: colossyan.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 19:15:48 2027 GMT
  host: www.colossyan.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 18:18:46 2027 GMT
  host: docs.colossyan.com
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
- cert_expires: Feb  5 16:23:26 2027 GMT
  host: app.colossyan.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Colossyan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Colossyan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Colossyan
provider_slug: colossyan
slug: colossyan-domain-security
source_filename: colossyan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.colossyan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:15:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.colossyan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:18:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.colossyan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:23:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: colossyan.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0\
  \ issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/colossyan/security/colossyan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Video Generation
- Avatars
- Learning and Development
---
