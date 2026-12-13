---
api_specs:
- filename: astroletra-com-openapi.yml
  format: yaml
  label: API del cielo de Astroletra (Astroletra Sky API)
  slug: astroletra-sky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astroletra-com/openapi/astroletra-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: astroletra.com
  spf: true
hosts:
- cert_expires: Feb  5 23:04:34 2027 GMT
  host: astroletra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 18:45:36 2027 GMT
  host: api.astroletra.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Astroletra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astroletra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Astroletra
provider_slug: astroletra-com
slug: astroletra-com-domain-security
source_filename: astroletra-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astroletra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:04:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.astroletra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:45:36 2027 GMT\n  hsts: null\ndomains:\n- domain: astroletra.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astroletra-com/security/astroletra-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Astrology
- Horoscope
- Moon Phase
- Open Data
- Spanish
---
