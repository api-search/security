---
api_specs:
- filename: mana-am-agents-api-openapi.yml
  format: yaml
  label: Mana Agents API
  slug: mana-am-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mana-am/openapi/mana-am-agents-api-openapi.yml
- filename: mana-am-apps-api-openapi.yml
  format: yaml
  label: Mana Apps API
  slug: mana-am-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mana-am/openapi/mana-am-apps-api-openapi.yml
- filename: mana-am-community-api-openapi.yml
  format: yaml
  label: Mana Community API
  slug: mana-am-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mana-am/openapi/mana-am-community-api-openapi.yml
- filename: mana-am-discovery-api-openapi.yml
  format: yaml
  label: Mana Discovery API
  slug: mana-am-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mana-am/openapi/mana-am-discovery-api-openapi.yml
- filename: mana-am-users-api-openapi.yml
  format: yaml
  label: Mana Users API
  slug: mana-am-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mana-am/openapi/mana-am-users-api-openapi.yml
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
  domain: mana.am
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 08:25:59 2027 GMT
  host: mana.am
  hsts: false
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
- cert_expires: Feb  8 18:49:06 2027 GMT
  host: api.mana.am
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mana, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mana
provider_slug: mana-am
slug: mana-am-domain-security
source_filename: mana-am-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mana.am\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:25:59 2027 GMT\n  hsts: false\n- host: api.mana.am\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:49:06 2027 GMT\n  hsts: null\ndomains:\n- domain: mana.am\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mana-am/security/mana-am-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Personal Agent
- I Phone
- No-Code
- Creative Tools
---
