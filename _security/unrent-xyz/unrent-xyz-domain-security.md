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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unrent.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 17:12:11 2027 GMT
  host: unrent.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unrent.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:12:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unrent.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unrent-xyz/security/unrent-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Solana
- Finance
- Cryptocurrency
- Reclamation
---
