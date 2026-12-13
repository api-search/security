---
api_specs:
- filename: marvel-characters-api-openapi.yml
  format: yaml
  label: Marvel Characters API
  slug: marvel-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marvel/openapi/marvel-characters-api-openapi.yml
- filename: marvel-comics-api-openapi.yml
  format: yaml
  label: Marvel Comics API
  slug: marvel-comics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marvel/openapi/marvel-comics-api-openapi.yml
- filename: marvel-creators-api-openapi.yml
  format: yaml
  label: Marvel Creators API
  slug: marvel-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marvel/openapi/marvel-creators-api-openapi.yml
- filename: marvel-events-api-openapi.yml
  format: yaml
  label: Marvel Events API
  slug: marvel-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marvel/openapi/marvel-events-api-openapi.yml
- filename: marvel-series-api-openapi.yml
  format: yaml
  label: Marvel Series API
  slug: marvel-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marvel/openapi/marvel-series-api-openapi.yml
- filename: marvel-stories-api-openapi.yml
  format: yaml
  label: Marvel Stories API
  slug: marvel-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marvel/openapi/marvel-stories-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: marvel.com
  spf: true
hosts:
- cert_expires: May 24 08:30:25 2027 GMT
  host: developer.marvel.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.marvel.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 24 08:30:25 2027 GMT
  host: gateway.marvel.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Marvel Entertainment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marvel Entertainment, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Marvel Entertainment
provider_slug: marvel
slug: marvel-domain-security
source_filename: marvel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.marvel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 08:30:25 2027 GMT\n  hsts: null\n- host: www.marvel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\n- host: gateway.marvel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 08:30:25 2027 GMT\n  hsts: null\ndomains:\n- domain: marvel.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marvel/security/marvel-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Characters
- Comics
- Entertainment
- Event
- Media
- Series
- Stories
---
