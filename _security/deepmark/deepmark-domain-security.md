---
api_specs:
- filename: deepmark-openapi-generated.yml
  format: yaml
  label: DeepMark Client API
  slug: deepmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepmark/openapi/_ae-authored/deepmark-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: deepmark.me
  spf: true
hosts:
- cert_expires: Jan 21 07:10:42 2027 GMT
  host: www.deepmark.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DeepMark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepMark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DeepMark
provider_slug: deepmark
slug: deepmark-domain-security
source_filename: deepmark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deepmark.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:10:42 2027 GMT\n  hsts: false\ndomains:\n- domain: deepmark.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepmark/security/deepmark-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Watermarking
- Artificial Intelligence
- Voice AI
- Audio
- Content Provenance
- Authentication
- Compliance
- Deepfake Detection
---
