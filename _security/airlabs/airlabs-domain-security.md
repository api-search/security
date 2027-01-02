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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airlabs.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 27 21:42:58 2027 GMT
  host: www.airlabs.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 21:42:58 2027 GMT
  host: airlabs.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Airlabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airlabs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Airlabs
provider_slug: airlabs
slug: airlabs-domain-security
source_filename: airlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airlabs.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:42:58 2027 GMT\n  hsts: false\n- host: airlabs.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:42:58 2027 GMT\n  hsts: false\ndomains:\n- domain: airlabs.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
