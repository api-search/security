---
api_specs:
- filename: vibeapihub-com-a2a-api-openapi.yml
  format: yaml
  label: Vibe API Hub A2a API
  slug: vibeapihub-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeapihub-com/openapi/vibeapihub-com-a2a-api-openapi.yml
- filename: vibeapihub-com-catalog-json-api-openapi.yml
  format: yaml
  label: Vibe API Hub Catalog.json API
  slug: vibeapihub-com-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeapihub-com/openapi/vibeapihub-com-catalog-json-api-openapi.yml
- filename: vibeapihub-com-quote-api-openapi.yml
  format: yaml
  label: Vibe API Hub Quote API
  slug: vibeapihub-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeapihub-com/openapi/vibeapihub-com-quote-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vibeapihub.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 11:51:00 2027 GMT
  host: vibeapihub.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vibe API Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vibe API Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Vibe API Hub
provider_slug: vibeapihub-com
slug: vibeapihub-com-domain-security
source_filename: vibeapihub-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vibeapihub.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:51:00 2027 GMT\n  hsts: false\ndomains:\n- domain: vibeapihub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vibeapihub-com/security/vibeapihub-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Agentic Commerce
- A2A
- Wellness
- E-Commerce
- Checkout
- Leadership Training
---
