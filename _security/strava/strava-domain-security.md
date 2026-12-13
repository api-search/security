---
api_specs:
- filename: strava-activities-api-openapi.yml
  format: yaml
  label: Strava Activities API
  slug: strava-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-activities-api-openapi.yml
- filename: strava-athletes-api-openapi.yml
  format: yaml
  label: Strava Athletes API
  slug: strava-athletes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-athletes-api-openapi.yml
- filename: strava-clubs-api-openapi.yml
  format: yaml
  label: Strava Clubs API
  slug: strava-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-clubs-api-openapi.yml
- filename: strava-gear-api-openapi.yml
  format: yaml
  label: Strava Gear API
  slug: strava-gear-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-gear-api-openapi.yml
- filename: strava-routes-api-openapi.yml
  format: yaml
  label: Strava Routes API
  slug: strava-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-routes-api-openapi.yml
- filename: strava-segment-efforts-api-openapi.yml
  format: yaml
  label: Strava Segment Efforts API
  slug: strava-segment-efforts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-segment-efforts-api-openapi.yml
- filename: strava-segments-api-openapi.yml
  format: yaml
  label: Strava Segments API
  slug: strava-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-segments-api-openapi.yml
- filename: strava-streams-api-openapi.yml
  format: yaml
  label: Strava Streams API
  slug: strava-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-streams-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: strava.com
  spf: true
hosts:
- cert_expires: Mar 19 20:56:39 2027 GMT
  host: www.strava.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 19 20:56:39 2027 GMT
  host: developers.strava.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Strava Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strava, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Strava
provider_slug: strava
slug: strava-domain-security
source_filename: strava-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.strava.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 20:56:39 2027 GMT\n  hsts: false\n- host: developers.strava.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 20:56:39 2027 GMT\n  hsts: false\ndomains:\n- domain: strava.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strava/security/strava-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cycling
- Fitness
- Fitness Tracking
- Running
- Sports
---
