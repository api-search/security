---
api_specs:
- filename: memoryplugin-com-buckets-api-openapi.yml
  format: yaml
  label: MemoryPlugin Buckets API
  slug: memoryplugin-com-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-buckets-api-openapi.yml
- filename: memoryplugin-com-chat-history-api-openapi.yml
  format: yaml
  label: MemoryPlugin Chat History API
  slug: memoryplugin-com-chat-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-chat-history-api-openapi.yml
- filename: memoryplugin-com-memories-api-openapi.yml
  format: yaml
  label: MemoryPlugin Memories API
  slug: memoryplugin-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-memories-api-openapi.yml
- filename: memoryplugin-com-memory-api-openapi.yml
  format: yaml
  label: MemoryPlugin Memory API
  slug: memoryplugin-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-memory-api-openapi.yml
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
  domain: memoryplugin.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 20:59:13 2027 GMT
  host: memoryplugin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 08:49:14 2027 GMT
  host: help.memoryplugin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 09:03:41 2027 GMT
  host: www.memoryplugin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MemoryPlugin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MemoryPlugin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MemoryPlugin
provider_slug: memoryplugin-com
slug: memoryplugin-com-domain-security
source_filename: memoryplugin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memoryplugin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 20:59:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.memoryplugin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:49:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.memoryplugin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 09:03:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: memoryplugin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/memoryplugin-com/security/memoryplugin-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Memory
- Integration
- Software-as-a-Service
- Productivity
---
