---
api_specs:
- filename: snipe-it-file-api-openapi.yml
  format: yaml
  label: Snipe-IT File API
  slug: snipe-it-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipe-it/openapi/snipe-it-file-api-openapi.yml
- filename: snipe-it-files-api-openapi.yml
  format: yaml
  label: Snipe-IT Files API
  slug: snipe-it-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipe-it/openapi/snipe-it-files-api-openapi.yml
- filename: snipe-it-hardware-api-openapi.yml
  format: yaml
  label: Snipe-IT Hardware API
  slug: snipe-it-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipe-it/openapi/snipe-it-hardware-api-openapi.yml
- filename: snipe-it-models-api-openapi.yml
  format: yaml
  label: Snipe-IT Models API
  slug: snipe-it-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipe-it/openapi/snipe-it-models-api-openapi.yml
- filename: snipe-it-snipe-it-api-api-openapi.yml
  format: yaml
  label: Snipe-IT Snipe IT API
  slug: snipe-it-snipe-it-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipe-it/openapi/snipe-it-snipe-it-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@grokability.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snipeitapp.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  4 18:10:51 2027 GMT
  host: snipeitapp.com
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: snipe-it.readme.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Snipe-IT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snipe-IT, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Snipe-IT
provider_slug: snipe-it
slug: snipe-it-domain-security
source_filename: snipe-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snipeitapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:10:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: snipe-it.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snipeitapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@grokability.com\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snipe-it/security/snipe-it-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IT Asset Management
- Open Source
- Cloud Hosting
- REST API
- Security
- Support
- Software
---
