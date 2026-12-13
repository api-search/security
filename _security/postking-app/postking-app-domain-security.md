---
api_specs:
- filename: postking-app-agent-api-openapi.yml
  format: yaml
  label: PostKing Agent API
  slug: postking-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postking-app/openapi/postking-app-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postking.app
  spf: true
hosts:
- cert_expires: Jan 14 13:53:14 2027 GMT
  host: postking.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostKing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostKing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PostKing
provider_slug: postking-app
slug: postking-app-domain-security
source_filename: postking-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postking.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 13:53:14 2027 GMT\n  hsts: false\ndomains:\n- domain: postking.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postking-app/security/postking-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SEO
- Content Automation
- Social Media
- Artificial Intelligence
- Marketing
---
