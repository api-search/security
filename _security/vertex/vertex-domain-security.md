---
api_specs:
- filename: vertex-documents-api-openapi.yml
  format: yaml
  label: Vertex Documents API
  slug: vertex-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-documents-api-openapi.yml
- filename: vertex-problems-api-openapi.yml
  format: yaml
  label: Vertex Problems API
  slug: vertex-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-problems-api-openapi.yml
- filename: vertex-project-api-openapi.yml
  format: yaml
  label: Vertex Project API
  slug: vertex-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-project-api-openapi.yml
- filename: vertex-reports-api-openapi.yml
  format: yaml
  label: Vertex Reports API
  slug: vertex-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-reports-api-openapi.yml
- filename: vertex-schedules-api-openapi.yml
  format: yaml
  label: Vertex Schedules API
  slug: vertex-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-schedules-api-openapi.yml
- filename: vertex-templates-api-openapi.yml
  format: yaml
  label: Vertex Templates API
  slug: vertex-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-templates-api-openapi.yml
- filename: vertex-vertex-api-api-openapi.yml
  format: yaml
  label: Vertex Vertex API
  slug: vertex-vertex-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-vertex-api-api-openapi.yml
- filename: vertex-vertex-ws-api-openapi.yml
  format: yaml
  label: Vertex Vertex Ws API
  slug: vertex-vertex-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertex/openapi/vertex-vertex-ws-api-openapi.yml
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
  domain: vertexinc.com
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
  - github
  - google
  - microsoft
  - miro
  - notion
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 15:23:44 2027 GMT
  host: www.vertexinc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 11:52:48 2027 GMT
  host: developer.vertexinc.com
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
- cert_expires: Mar  9 22:57:50 2027 GMT
  host: dash.readme.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vertex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vertex, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vertex
provider_slug: vertex
slug: vertex-domain-security
source_filename: vertex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vertexinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.vertexinc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 11:52:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dash.readme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:57:50 2027 GMT\n  hsts: null\ndomains:\n- domain: vertexinc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - github\n\
  \  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertex/security/vertex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tax
- Compliance
- Automation
---
