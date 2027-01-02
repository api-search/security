---
api_specs:
- filename: pixabay-openapi-generated.yml
  format: yaml
  label: Pixabay API
  slug: pixabay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixabay/openapi/_ae-authored/pixabay-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: pixabay.com
  spf: true
hosts:
- cert_expires: Feb  7 05:38:30 2027 GMT
  host: pixabay.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pixabay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixabay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Pixabay
provider_slug: pixabay
slug: pixabay-domain-security
source_filename: pixabay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixabay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:38:30 2027 GMT\n  hsts: null\ndomains:\n- domain: pixabay.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixabay/security/pixabay-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Stock Media
- Image
- Video
- Illustrations
- Free
- Search
---
