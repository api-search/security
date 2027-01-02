---
api_specs:
- filename: striim-application-api-openapi.yml
  format: yaml
  label: Striim Application API
  slug: striim-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-application-api-openapi.yml
- filename: striim-applicationmetadata-api-openapi.yml
  format: yaml
  label: Striim Application Metadata API
  slug: striim-applicationmetadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-applicationmetadata-api-openapi.yml
- filename: striim-checkpoint-api-openapi.yml
  format: yaml
  label: Striim Checkpoint API
  slug: striim-checkpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-checkpoint-api-openapi.yml
- filename: striim-monitoring-api-openapi.yml
  format: yaml
  label: Striim Monitoring API
  slug: striim-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-monitoring-api-openapi.yml
- filename: striim-template-api-openapi.yml
  format: yaml
  label: Striim Template API
  slug: striim-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-template-api-openapi.yml
- filename: striim-tqlfiles-api-openapi.yml
  format: yaml
  label: Striim Tqlfiles API
  slug: striim-tqlfiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-tqlfiles-api-openapi.yml
- filename: striim-tungsten-api-openapi.yml
  format: yaml
  label: Striim Tungsten API
  slug: striim-tungsten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/striim/openapi/striim-tungsten-api-openapi.yml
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
  domain: striim.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jun 11 05:30:36 2027 GMT
  host: www.striim.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: striim.stoplight.io
  hsts: null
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
name: Striim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Striim, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Striim
provider_slug: striim
slug: striim-domain-security
source_filename: striim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.striim.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:30:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: striim.stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\ndomains:\n- domain: striim.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stoplight.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/striim/security/striim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Streaming
- Change Data Capture
- Real-Time
- Data Integration
- Streaming Analytics
---
