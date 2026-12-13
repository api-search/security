---
api_specs:
- filename: jivox-openapi-generated.yml
  format: yaml
  label: DaVinci Commerce API
  slug: jivox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jivox/openapi/_ae-authored/jivox-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: davincicommerce.ai
  spf: true
hosts:
- cert_expires: Jan  9 14:44:35 2027 GMT
  host: davincicommerce.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DaVinci Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DaVinci Commerce, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DaVinci Commerce
provider_slug: jivox
slug: jivox-domain-security
source_filename: jivox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: davincicommerce.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 14:44:35 2027 GMT\n  hsts: false\ndomains:\n- domain: davincicommerce.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jivox/security/jivox-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Commerce
- Advertising
- Personalization
- Platform
---
