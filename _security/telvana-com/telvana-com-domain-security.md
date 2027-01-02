---
api_specs:
- filename: telvana-com-agents-api-openapi.yml
  format: yaml
  label: Telvana Agents API
  slug: telvana-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-agents-api-openapi.yml
- filename: telvana-com-conversations-api-openapi.yml
  format: yaml
  label: Telvana Conversations API
  slug: telvana-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-conversations-api-openapi.yml
- filename: telvana-com-knowledge-bases-api-openapi.yml
  format: yaml
  label: Telvana Knowledge Bases API
  slug: telvana-com-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-knowledge-bases-api-openapi.yml
- filename: telvana-com-outbound-api-openapi.yml
  format: yaml
  label: Telvana Outbound API
  slug: telvana-com-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-outbound-api-openapi.yml
- filename: telvana-com-sms-api-openapi.yml
  format: yaml
  label: Telvana SMS API
  slug: telvana-com-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-sms-api-openapi.yml
- filename: telvana-com-tags-api-openapi.yml
  format: yaml
  label: Telvana Tags API
  slug: telvana-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-tags-api-openapi.yml
- filename: telvana-com-webhooks-api-openapi.yml
  format: yaml
  label: Telvana Webhooks API
  slug: telvana-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: telvana.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: telvana.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  3 23:59:59 2027 GMT
  host: api.telvana.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Telvana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Telvana, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Telvana
provider_slug: telvana-com
slug: telvana-com-domain-security
source_filename: telvana-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: telvana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.telvana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: telvana.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/telvana-com/security/telvana-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Contact Center
- Voice
- SMS
- Web Chat
---
