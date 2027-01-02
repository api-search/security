---
api_specs:
- filename: songstats-artists-api-openapi.yml
  format: yaml
  label: Songstats Artists API
  slug: songstats-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songstats/openapi/songstats-artists-api-openapi.yml
- filename: songstats-collaborators-api-openapi.yml
  format: yaml
  label: Songstats Collaborators API
  slug: songstats-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songstats/openapi/songstats-collaborators-api-openapi.yml
- filename: songstats-info-api-openapi.yml
  format: yaml
  label: Songstats Info API
  slug: songstats-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songstats/openapi/songstats-info-api-openapi.yml
- filename: songstats-labels-api-openapi.yml
  format: yaml
  label: Songstats Labels API
  slug: songstats-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songstats/openapi/songstats-labels-api-openapi.yml
- filename: songstats-tracks-api-openapi.yml
  format: yaml
  label: Songstats Tracks API
  slug: songstats-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songstats/openapi/songstats-tracks-api-openapi.yml
- filename: songstats-stations-api-openapi.yml
  format: yaml
  label: Songstats Stations API
  slug: songstats-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songstats/openapi/songstats-stations-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: songstats.com
  spf: true
hosts:
- cert_expires: Feb 28 08:03:46 2027 GMT
  host: songstats.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 08:03:46 2027 GMT
  host: docs.songstats.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 08:03:46 2027 GMT
  host: api.songstats.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Songstats Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Songstats, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Songstats
provider_slug: songstats
slug: songstats-domain-security
source_filename: songstats-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: songstats.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.songstats.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.songstats.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:03:46 2027 GMT\n  hsts: null\ndomains:\n- domain: songstats.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/songstats/security/songstats-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Music
- Streaming
- Artists
- Tracks
- Labels
---
