---
api_specs:
- filename: tagmango-openapi-generated.yml
  format: yaml
  label: TagMango External API
  slug: tagmango-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagmango/openapi/_ae-authored/tagmango-openapi-generated.yml
- filename: tagmango-openapi-generated.yml
  format: yaml
  label: TagMango Integration APIs and Webhooks
  slug: tagmango-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagmango/openapi/_ae-authored/tagmango-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tagmango.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.tagmango.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TagMango Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TagMango, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TagMango
provider_slug: tagmango
slug: tagmango-domain-security
source_filename: tagmango-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tagmango.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tagmango.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tagmango/security/tagmango-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Creator Economy
- Courses
- Community
- Coaching
- Webhook
- Payments
---
