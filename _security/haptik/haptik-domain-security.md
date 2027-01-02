---
api_specs:
- filename: haptik-gccs-ws-api-openapi.yml
  format: yaml
  label: Haptik Gccs Ws API
  slug: haptik-gccs-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haptik/openapi/haptik-gccs-ws-api-openapi.yml
- filename: haptik-haptik-api-api-openapi.yml
  format: yaml
  label: Haptik Haptik API
  slug: haptik-haptik-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haptik/openapi/haptik-haptik-api-api-openapi.yml
- filename: haptik-integration-api-openapi.yml
  format: yaml
  label: Haptik Integration API
  slug: haptik-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haptik/openapi/haptik-integration-api-openapi.yml
- filename: haptik-log-file-from-user-api-openapi.yml
  format: yaml
  label: Haptik Log File From User API
  slug: haptik-log-file-from-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haptik/openapi/haptik-log-file-from-user-api-openapi.yml
- filename: haptik-mogambo-api-api-openapi.yml
  format: yaml
  label: Haptik Mogambo API
  slug: haptik-mogambo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haptik/openapi/haptik-mogambo-api-api-openapi.yml
- filename: haptik-user-api-openapi.yml
  format: yaml
  label: Haptik User API
  slug: haptik-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haptik/openapi/haptik-user-api-openapi.yml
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
  domain: haptik.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: haptikapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 20:22:54 2027 GMT
  host: www.haptik.ai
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
- cert_expires: Mar 12 20:22:47 2027 GMT
  host: docs.haptik.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 05:13:38 2027 GMT
  host: staging-messenger.haptikapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Haptik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Haptik, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Haptik
provider_slug: haptik
slug: haptik-domain-security
source_filename: haptik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.haptik.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:22:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.haptik.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 20:22:47 2027 GMT\n  hsts: null\n- host: staging-messenger.haptikapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 05:13:38 2027 GMT\n  hsts: null\ndomains:\n- domain: haptik.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: haptikapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/haptik/security/haptik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Messaging
- Enterprise
---
