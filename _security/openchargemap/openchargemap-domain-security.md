---
api_specs:
- filename: openchargemap-comment-api-openapi.yml
  format: yaml
  label: Open Charge Map Comment API
  slug: openchargemap-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-comment-api-openapi.yml
- filename: openchargemap-mediaitem-api-openapi.yml
  format: yaml
  label: Open Charge Map Mediaitem API
  slug: openchargemap-mediaitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-mediaitem-api-openapi.yml
- filename: openchargemap-poi-api-openapi.yml
  format: yaml
  label: Open Charge Map Poi API
  slug: openchargemap-poi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-poi-api-openapi.yml
- filename: openchargemap-profile-api-openapi.yml
  format: yaml
  label: Open Charge Map Profile API
  slug: openchargemap-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-profile-api-openapi.yml
- filename: openchargemap-cdrs-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Cdrs Controller API
  slug: openchargemap-cdrs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-cdrs-controller-api-openapi.yml
- filename: openchargemap-charging-profiles-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Charging Profiles Controller API
  slug: openchargemap-charging-profiles-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-charging-profiles-controller-api-openapi.yml
- filename: openchargemap-commands-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Commands Controller API
  slug: openchargemap-commands-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-commands-controller-api-openapi.yml
- filename: openchargemap-credentials-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Credentials Controller API
  slug: openchargemap-credentials-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-credentials-controller-api-openapi.yml
- filename: openchargemap-locations-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Locations Controller API
  slug: openchargemap-locations-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-locations-controller-api-openapi.yml
- filename: openchargemap-sessions-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Sessions Controller API
  slug: openchargemap-sessions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-sessions-controller-api-openapi.yml
- filename: openchargemap-tariffs-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Tariffs Controller API
  slug: openchargemap-tariffs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-tariffs-controller-api-openapi.yml
- filename: openchargemap-tokens-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Tokens Controller API
  slug: openchargemap-tokens-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-tokens-controller-api-openapi.yml
- filename: openchargemap-versions-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Versions Controller API
  slug: openchargemap-versions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-versions-controller-api-openapi.yml
- filename: openchargemap-open-api-api-openapi.yml
  format: yaml
  label: Open Charge Map Open API
  slug: openchargemap-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-open-api-api-openapi.yml
- filename: openchargemap-reference-data-api-openapi.yml
  format: yaml
  label: Open Charge Map Reference Data API
  slug: openchargemap-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-reference-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openchargemap.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openchargemap.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Dec 21 18:24:19 2026 GMT
  host: openchargemap.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:02:51 2027 GMT
  host: api.openchargemap.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Charge Map Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Charge Map, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Open Charge Map
provider_slug: openchargemap
slug: openchargemap-domain-security
source_filename: openchargemap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openchargemap.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 21 18:24:19 2026 GMT\n  hsts: false\n- host: api.openchargemap.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:02:51 2027 GMT\n  hsts: null\ndomains:\n- domain: openchargemap.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openchargemap.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openchargemap/security/openchargemap-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Electric Vehicles
- EV Charging
- Charging Stations
- Points of Interest
- Open Data
- Geospatial
- Transportation
- Clean Energy
- Crowdsourced
- Registry
---
