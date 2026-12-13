---
api_specs:
- filename: selfbadge-com-organizations-api-openapi.yml
  format: yaml
  label: SelfBadge Organizations API
  slug: selfbadge-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-organizations-api-openapi.yml
- filename: selfbadge-com-partners-api-openapi.yml
  format: yaml
  label: SelfBadge Partners API
  slug: selfbadge-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-partners-api-openapi.yml
- filename: selfbadge-com-people-api-openapi.yml
  format: yaml
  label: SelfBadge People API
  slug: selfbadge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-people-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: selfbadge.com
  spf: true
hosts:
- cert_expires: Dec 28 08:33:47 2026 GMT
  host: selfbadge.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SelfBadge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SelfBadge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SelfBadge
provider_slug: selfbadge-com
slug: selfbadge-com-domain-security
source_filename: selfbadge-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: selfbadge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 08:33:47 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: selfbadge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/selfbadge-com/security/selfbadge-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Verified Profiles
- AI Check
- Structured Data
- Person Schema
- Organization Profiles
---
