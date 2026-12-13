---
api_specs:
- filename: postpen-ai-read-api-openapi.yml
  format: yaml
  label: PostPen Read API
  slug: postpen-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpen-ai/openapi/postpen-ai-read-api-openapi.yml
- filename: postpen-ai-write-api-openapi.yml
  format: yaml
  label: PostPen Write API
  slug: postpen-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpen-ai/openapi/postpen-ai-write-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postpen.ai
  spf: true
hosts:
- cert_expires: Dec 30 09:38:01 2026 GMT
  host: postpen.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostPen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostPen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PostPen
provider_slug: postpen-ai
slug: postpen-ai-domain-security
source_filename: postpen-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postpen.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 09:38:01 2026 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: postpen.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postpen-ai/security/postpen-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Artificial Intelligence
- Scheduling
- Automation
- Marketing
---
