---
api_specs:
- filename: inaturalist-annotations-api-openapi.yml
  format: yaml
  label: iNaturalist Annotations API
  slug: inaturalist-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-annotations-api-openapi.yml
- filename: inaturalist-comments-api-openapi.yml
  format: yaml
  label: iNaturalist Comments API
  slug: inaturalist-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-comments-api-openapi.yml
- filename: inaturalist-controlled-terms-api-openapi.yml
  format: yaml
  label: iNaturalist Controlled Terms API
  slug: inaturalist-controlled-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-controlled-terms-api-openapi.yml
- filename: inaturalist-flags-api-openapi.yml
  format: yaml
  label: iNaturalist Flags API
  slug: inaturalist-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-flags-api-openapi.yml
- filename: inaturalist-identifications-api-openapi.yml
  format: yaml
  label: iNaturalist Identifications API
  slug: inaturalist-identifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-identifications-api-openapi.yml
- filename: inaturalist-messages-api-openapi.yml
  format: yaml
  label: iNaturalist Messages API
  slug: inaturalist-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-messages-api-openapi.yml
- filename: inaturalist-observation-field-values-api-openapi.yml
  format: yaml
  label: iNaturalist Observation Field Values API
  slug: inaturalist-observation-field-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-observation-field-values-api-openapi.yml
- filename: inaturalist-observation-photos-api-openapi.yml
  format: yaml
  label: iNaturalist Observation Photos API
  slug: inaturalist-observation-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-observation-photos-api-openapi.yml
- filename: inaturalist-observation-tiles-api-openapi.yml
  format: yaml
  label: iNaturalist Observation Tiles API
  slug: inaturalist-observation-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-observation-tiles-api-openapi.yml
- filename: inaturalist-observations-api-openapi.yml
  format: yaml
  label: iNaturalist Observations API
  slug: inaturalist-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-observations-api-openapi.yml
- filename: inaturalist-photos-api-openapi.yml
  format: yaml
  label: iNaturalist Photos API
  slug: inaturalist-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-photos-api-openapi.yml
- filename: inaturalist-places-api-openapi.yml
  format: yaml
  label: iNaturalist Places API
  slug: inaturalist-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-places-api-openapi.yml
- filename: inaturalist-polygon-tiles-api-openapi.yml
  format: yaml
  label: iNaturalist Polygon Tiles API
  slug: inaturalist-polygon-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-polygon-tiles-api-openapi.yml
- filename: inaturalist-posts-api-openapi.yml
  format: yaml
  label: iNaturalist Posts API
  slug: inaturalist-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-posts-api-openapi.yml
- filename: inaturalist-project-observations-api-openapi.yml
  format: yaml
  label: iNaturalist Project Observations API
  slug: inaturalist-project-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-project-observations-api-openapi.yml
- filename: inaturalist-projects-api-openapi.yml
  format: yaml
  label: iNaturalist Projects API
  slug: inaturalist-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-projects-api-openapi.yml
- filename: inaturalist-search-api-openapi.yml
  format: yaml
  label: iNaturalist Search API
  slug: inaturalist-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-search-api-openapi.yml
- filename: inaturalist-taxa-api-openapi.yml
  format: yaml
  label: iNaturalist Taxa API
  slug: inaturalist-taxa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-taxa-api-openapi.yml
- filename: inaturalist-users-api-openapi.yml
  format: yaml
  label: iNaturalist Users API
  slug: inaturalist-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-users-api-openapi.yml
- filename: inaturalist-utfgrid-api-openapi.yml
  format: yaml
  label: iNaturalist UTFGrid API
  slug: inaturalist-utfgrid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inaturalist/openapi/inaturalist-utfgrid-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inaturalist.org
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 18:54:17 2027 GMT
  host: www.inaturalist.org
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
- cert_expires: May 27 23:59:59 2027 GMT
  host: api.inaturalist.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: iNaturalist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iNaturalist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: iNaturalist
provider_slug: inaturalist
slug: inaturalist-domain-security
source_filename: inaturalist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inaturalist.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:54:17 2027 GMT\n  hsts: false\n- host: api.inaturalist.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: inaturalist.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inaturalist/security/inaturalist-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Biodiversity
- Nature
- Citizen Science
- Wildlife
- Observations
- Taxa
- Ecology
---
