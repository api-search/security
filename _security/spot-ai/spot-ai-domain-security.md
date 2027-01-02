---
api_specs:
- filename: spot-ai-analytics-api-openapi.yml
  format: yaml
  label: Spot AI Analytics API
  slug: spot-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-analytics-api-openapi.yml
- filename: spot-ai-appliances-api-openapi.yml
  format: yaml
  label: Spot AI Appliances API
  slug: spot-ai-appliances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-appliances-api-openapi.yml
- filename: spot-ai-audio-api-openapi.yml
  format: yaml
  label: Spot AI Audio API
  slug: spot-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-audio-api-openapi.yml
- filename: spot-ai-cameras-api-openapi.yml
  format: yaml
  label: Spot AI Cameras API
  slug: spot-ai-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-cameras-api-openapi.yml
- filename: spot-ai-embeds-api-openapi.yml
  format: yaml
  label: Spot AI Embeds API
  slug: spot-ai-embeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-embeds-api-openapi.yml
- filename: spot-ai-historical-footage-api-openapi.yml
  format: yaml
  label: Spot AI Historical Footage API
  slug: spot-ai-historical-footage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-historical-footage-api-openapi.yml
- filename: spot-ai-integration-devices-api-openapi.yml
  format: yaml
  label: Spot AI Integration Devices API
  slug: spot-ai-integration-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-integration-devices-api-openapi.yml
- filename: spot-ai-integration-event-types-api-openapi.yml
  format: yaml
  label: Spot AI Integration Event Types API
  slug: spot-ai-integration-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-integration-event-types-api-openapi.yml
- filename: spot-ai-integration-events-api-openapi.yml
  format: yaml
  label: Spot AI Integration Events API
  slug: spot-ai-integration-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-integration-events-api-openapi.yml
- filename: spot-ai-integrations-api-openapi.yml
  format: yaml
  label: Spot AI Integrations API
  slug: spot-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-integrations-api-openapi.yml
- filename: spot-ai-locations-api-openapi.yml
  format: yaml
  label: Spot AI Locations API
  slug: spot-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-locations-api-openapi.yml
- filename: spot-ai-lpi-api-openapi.yml
  format: yaml
  label: Spot AI LPI API
  slug: spot-ai-lpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-lpi-api-openapi.yml
- filename: spot-ai-lpr-api-openapi.yml
  format: yaml
  label: Spot AI LPR API
  slug: spot-ai-lpr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-lpr-api-openapi.yml
- filename: spot-ai-shared-search-api-openapi.yml
  format: yaml
  label: Spot AI Shared Search API
  slug: spot-ai-shared-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-shared-search-api-openapi.yml
- filename: spot-ai-zones-api-openapi.yml
  format: yaml
  label: Spot AI Zones API
  slug: spot-ai-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-ai/openapi/spot-ai-zones-api-openapi.yml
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
  domain: spot.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 24 20:48:12 2027 GMT
  host: www.spot.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 23:56:22 2027 GMT
  host: developers.spot.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 19:48:07 2027 GMT
  host: dev-api.spot.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spot AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spot AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spot AI
provider_slug: spot-ai
slug: spot-ai-domain-security
source_filename: spot-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:48:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.spot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:56:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev-api.spot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:48:07 2027 GMT\n  hsts: null\ndomains:\n- domain: spot.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spot-ai/security/spot-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video
- Physical Security
- Surveillance
- Computer Vision
- Artificial Intelligence
- Camera
- Analytics
- License Plate Recognition
- Webhook
- Integration
---
