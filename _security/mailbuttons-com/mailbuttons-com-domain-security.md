---
api_specs:
- filename: mailbuttons-com-auth-api-openapi.yml
  format: yaml
  label: Mailbuttons Auth API
  slug: mailbuttons-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-auth-api-openapi.yml
- filename: mailbuttons-com-jmap-api-openapi.yml
  format: yaml
  label: Mailbuttons Jmap API
  slug: mailbuttons-com-jmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-jmap-api-openapi.yml
- filename: mailbuttons-com-mailboxes-api-openapi.yml
  format: yaml
  label: Mailbuttons Mailboxes API
  slug: mailbuttons-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-mailboxes-api-openapi.yml
- filename: mailbuttons-com-memory-api-openapi.yml
  format: yaml
  label: Mailbuttons Memory API
  slug: mailbuttons-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-memory-api-openapi.yml
- filename: mailbuttons-com-policy-api-openapi.yml
  format: yaml
  label: Mailbuttons Policy API
  slug: mailbuttons-com-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-policy-api-openapi.yml
- filename: mailbuttons-com-send-api-openapi.yml
  format: yaml
  label: Mailbuttons Send API
  slug: mailbuttons-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-send-api-openapi.yml
- filename: mailbuttons-com-threads-api-openapi.yml
  format: yaml
  label: Mailbuttons Threads API
  slug: mailbuttons-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-threads-api-openapi.yml
- filename: mailbuttons-com-webhooks-api-openapi.yml
  format: yaml
  label: Mailbuttons Webhooks API
  slug: mailbuttons-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailbuttons-com/openapi/mailbuttons-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mailbuttons.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mbag.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jan 18 20:16:32 2027 GMT
  host: mailbuttons.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 26 23:25:37 2027 GMT
  host: mbag.ai
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mailbuttons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailbuttons, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Mailbuttons
provider_slug: mailbuttons-com
slug: mailbuttons-com-domain-security
source_filename: mailbuttons-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailbuttons.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:16:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mbag.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:25:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mailbuttons.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mbag.ai\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailbuttons-com/security/mailbuttons-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Agents
- Quoting
---
