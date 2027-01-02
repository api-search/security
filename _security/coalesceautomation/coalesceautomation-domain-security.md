---
api_specs:
- filename: coalesceautomation-coalesceautomation-api-api-openapi.yml
  format: yaml
  label: Coalesceautomation Coalesceautomation API
  slug: coalesceautomation-coalesceautomation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesceautomation/openapi/coalesceautomation-coalesceautomation-api-api-openapi.yml
- filename: coalesceautomation-environments-api-openapi.yml
  format: yaml
  label: Coalesceautomation Environments API
  slug: coalesceautomation-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesceautomation/openapi/coalesceautomation-environments-api-openapi.yml
- filename: coalesceautomation-projects-api-openapi.yml
  format: yaml
  label: Coalesceautomation Projects API
  slug: coalesceautomation-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesceautomation/openapi/coalesceautomation-projects-api-openapi.yml
- filename: coalesceautomation-public-api-openapi.yml
  format: yaml
  label: Coalesceautomation Public API
  slug: coalesceautomation-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesceautomation/openapi/coalesceautomation-public-api-openapi.yml
- filename: coalesceautomation-scheduler-api-openapi.yml
  format: yaml
  label: Coalesceautomation Scheduler API
  slug: coalesceautomation-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesceautomation/openapi/coalesceautomation-scheduler-api-openapi.yml
- filename: coalesceautomation-workspaces-api-openapi.yml
  format: yaml
  label: Coalesceautomation Workspaces API
  slug: coalesceautomation-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesceautomation/openapi/coalesceautomation-workspaces-api-openapi.yml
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
  domain: coalesce.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa:
  - 0 issuewild "pki.goog"
  - 0 issue "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: castordoc.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  6 21:18:19 2027 GMT
  host: coalesce.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:13:54 2027 GMT
  host: docs.coalesce.io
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
- cert_expires: Feb 16 05:57:16 2027 GMT
  host: api.castordoc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coalesceautomation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coalesceautomation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coalesceautomation
provider_slug: coalesceautomation
slug: coalesceautomation-domain-security
source_filename: coalesceautomation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coalesce.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:18:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.coalesce.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:13:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.castordoc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:57:16 2027 GMT\n  hsts: null\ndomains:\n- domain: coalesce.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: castordoc.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coalesceautomation/security/coalesceautomation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Platform
- Automation
- Metadata
- Cloud Integration
- Artificial Intelligence
- San Francisco
---
