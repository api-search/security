---
api_specs:
- filename: collectors-psa-public-api-methods-api-openapi.yml
  format: yaml
  label: Collectors PSA Public API Methods API
  slug: collectors-psa-public-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectors/openapi/collectors-psa-public-api-methods-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: collectors.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: psacard.com
  spf: true
hosts:
- cert_expires: Feb 24 03:12:32 2027 GMT
  host: www.collectors.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 04:52:41 2027 GMT
  host: www.psacard.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 05:09:19 2027 GMT
  host: api.psacard.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Collectors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Collectors, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Collectors
provider_slug: collectors
slug: collectors-domain-security
source_filename: collectors-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.collectors.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:12:32 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: www.psacard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:52:41 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.psacard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 05:09:19 2027 GMT\n  hsts: null\ndomains:\n- domain: collectors.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: psacard.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/collectors/security/collectors-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Collectibles
- Authentication
- Grading
- Trading Cards
- Verification
---
