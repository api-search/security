---
api_specs:
- filename: realeyes-ai-openapi-generated.yml
  format: yaml
  label: Realeyes API
  slug: realeyes-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realeyes-ai/openapi/_ae-authored/realeyes-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: realeyes.ai
  spf: true
hosts:
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: realeyes.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Realeyes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Realeyes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Realeyes
provider_slug: realeyes-ai
slug: realeyes-ai-domain-security
source_filename: realeyes-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realeyes.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: realeyes.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realeyes-ai/security/realeyes-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Human Verification
- Artificial Intelligence
- Fraud Prevention
- API Platform
- Realeyes
---
