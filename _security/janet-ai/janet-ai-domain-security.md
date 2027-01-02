---
api_specs:
- filename: janet-ai-openapi-generated.yml
  format: yaml
  label: Janet AI API
  slug: janet-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/janet-ai/openapi/_ae-authored/janet-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: janet.ai
  spf: true
hosts:
- cert_expires: Feb 10 02:52:42 2027 GMT
  host: janet.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Janet AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Janet AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Janet AI
provider_slug: janet-ai
slug: janet-ai-domain-security
source_filename: janet-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: janet.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:52:42 2027 GMT\n  hsts: null\ndomains:\n- domain: janet.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/janet-ai/security/janet-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
