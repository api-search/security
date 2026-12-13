---
api_specs:
- filename: duckduckgo-instant-answers-api-openapi.yml
  format: yaml
  label: DuckDuckGo Instant Answers API
  slug: duckduckgo-instant-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckduckgo/openapi/duckduckgo-instant-answers-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: duckduckgo.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: duck.ai
  spf: false
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: duckduckgo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 20 03:23:39 2027 GMT
  host: duck.ai
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.duckduckgo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DuckDuckGo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DuckDuckGo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DuckDuckGo
provider_slug: duckduckgo
slug: duckduckgo-domain-security
source_filename: duckduckgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duckduckgo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: duck.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:23:39 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.duckduckgo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: duckduckgo.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: duck.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duckduckgo/security/duckduckgo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Privacy
- Browser
- AI Chat
- Email Protection
- VPN
- Trackers
- Identity
---
