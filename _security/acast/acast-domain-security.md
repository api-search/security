---
api_specs:
- filename: acast-ad-markers-api-openapi.yml
  format: yaml
  label: Acast Ad Markers API
  slug: acast-ad-markers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acast/openapi/acast-ad-markers-api-openapi.yml
- filename: acast-episodes-api-openapi.yml
  format: yaml
  label: Acast Episodes API
  slug: acast-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acast/openapi/acast-episodes-api-openapi.yml
- filename: acast-shows-api-openapi.yml
  format: yaml
  label: Acast Shows API
  slug: acast-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acast/openapi/acast-shows-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "microsoft.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:domains@acast.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: acast.com
  spf: true
hosts:
- cert_expires: Jun  2 12:03:18 2027 GMT
  host: www.acast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: learn.acast.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: api.acast.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Acast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acast, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Acast
provider_slug: acast
slug: acast-domain-security
source_filename: acast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acast.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 12:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.acast.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\n- host: api.acast.com\n  https: false\ndomains:\n- domain: acast.com\n  dnssec: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"microsoft.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:domains@acast.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acast/security/acast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcasts
- Podcast Hosting
- Publishing
- Advertising
- Monetization
- Media
- Audio
---
