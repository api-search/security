---
api_specs:
- filename: airlabs-airlines-api-openapi.yml
  format: yaml
  label: Airlabs Airlines API
  slug: airlabs-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-airlines-api-openapi.yml
- filename: airlabs-airports-api-openapi.yml
  format: yaml
  label: Airlabs Airports API
  slug: airlabs-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-airports-api-openapi.yml
- filename: airlabs-alert-api-openapi.yml
  format: yaml
  label: Airlabs Alert API
  slug: airlabs-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-alert-api-openapi.yml
- filename: airlabs-cities-api-openapi.yml
  format: yaml
  label: Airlabs Cities API
  slug: airlabs-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-cities-api-openapi.yml
- filename: airlabs-delays-api-openapi.yml
  format: yaml
  label: Airlabs Delays API
  slug: airlabs-delays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-delays-api-openapi.yml
- filename: airlabs-fleets-api-openapi.yml
  format: yaml
  label: Airlabs Fleets API
  slug: airlabs-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-fleets-api-openapi.yml
- filename: airlabs-flight-api-openapi.yml
  format: yaml
  label: Airlabs Flight API
  slug: airlabs-flight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-flight-api-openapi.yml
- filename: airlabs-flights-api-openapi.yml
  format: yaml
  label: Airlabs Flights API
  slug: airlabs-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-flights-api-openapi.yml
- filename: airlabs-nearby-api-openapi.yml
  format: yaml
  label: Airlabs Nearby API
  slug: airlabs-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-nearby-api-openapi.yml
- filename: airlabs-routes-api-openapi.yml
  format: yaml
  label: Airlabs Routes API
  slug: airlabs-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-routes-api-openapi.yml
- filename: airlabs-schedules-api-openapi.yml
  format: yaml
  label: Airlabs Schedules API
  slug: airlabs-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-schedules-api-openapi.yml
- filename: airlabs-suggest-api-openapi.yml
  format: yaml
  label: Airlabs Suggest API
  slug: airlabs-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airlabs/openapi/airlabs-suggest-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: airlabs.co
  spf: true
hosts:
- cert_expires: Jan 27 21:42:58 2027 GMT
  host: www.airlabs.co
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 21:42:58 2027 GMT
  host: airlabs.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Airlabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airlabs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Airlabs
provider_slug: airlabs
slug: airlabs-domain-security
source_filename: airlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airlabs.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:42:58 2027 GMT\n  hsts: false\n- host: airlabs.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:42:58 2027 GMT\n  hsts: false\ndomains:\n- domain: airlabs.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airlabs/security/airlabs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Aviation
- Flights
- Airlines
- Airports
- Flight Tracking
- Flight Status
- Real-Time Data
- Cities
- Data
- Geography
- Location
- Reference Data
- Travel
---
