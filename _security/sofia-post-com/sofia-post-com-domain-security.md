---
api_specs:
- filename: sofia-post-com-openapi.yml
  format: yaml
  label: Sofia API
  slug: sofia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofia-post-com/openapi/sofia-post-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  domain: sofia-post.com
  spf: true
hosts:
- cert_expires: Jan 31 00:12:59 2027 GMT
  host: www.sofia-post.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sofia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sofia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sofia
provider_slug: sofia-post-com
slug: sofia-post-com-domain-security
source_filename: sofia-post-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sofia-post.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:12:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sofia-post.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sofia-post-com/security/sofia-post-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Social Media
- Publishing
- Scheduling
- Marketing
- Webhook
- MCP
- Small Business
---
