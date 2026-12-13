---
api_specs:
- filename: unrent-xyz-embed-api-openapi.yml
  format: yaml
  label: UNRENT Embed API
  slug: unrent-xyz-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-embed-api-openapi.yml
- filename: unrent-xyz-portfolio-api-openapi.yml
  format: yaml
  label: UNRENT Portfolio API
  slug: unrent-xyz-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-portfolio-api-openapi.yml
- filename: unrent-xyz-reclaim-api-openapi.yml
  format: yaml
  label: UNRENT Reclaim API
  slug: unrent-xyz-reclaim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-reclaim-api-openapi.yml
- filename: unrent-xyz-rent-status-api-openapi.yml
  format: yaml
  label: UNRENT Rent Status API
  slug: unrent-xyz-rent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-rent-status-api-openapi.yml
- filename: unrent-xyz-scan-api-openapi.yml
  format: yaml
  label: UNRENT Scan API
  slug: unrent-xyz-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-scan-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: unrent.xyz
  spf: false
hosts:
- cert_expires: Dec 30 17:53:52 2026 GMT
  host: unrent.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UNRENT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UNRENT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: UNRENT
provider_slug: unrent-xyz
slug: unrent-xyz-domain-security
source_filename: unrent-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unrent.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 17:53:52 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unrent.xyz\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unrent-xyz/security/unrent-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Solana
- Finance
- Cryptocurrency
- Reclamation
---
