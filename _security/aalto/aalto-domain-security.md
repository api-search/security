---
api_specs:
- filename: aalto-buildings-api-openapi.yml
  format: yaml
  label: Aalto University Buildings API
  slug: aalto-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-buildings-api-openapi.yml
- filename: aalto-groups-api-openapi.yml
  format: yaml
  label: Aalto University Groups API
  slug: aalto-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-groups-api-openapi.yml
- filename: aalto-organisational-data-api-openapi.yml
  format: yaml
  label: Aalto University Organisational Data API
  slug: aalto-organisational-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-organisational-data-api-openapi.yml
- filename: aalto-profiles-api-openapi.yml
  format: yaml
  label: Aalto University Profiles API
  slug: aalto-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-profiles-api-openapi.yml
- filename: aalto-projects-api-openapi.yml
  format: yaml
  label: Aalto University Projects API
  slug: aalto-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-projects-api-openapi.yml
- filename: aalto-research-outputs-api-openapi.yml
  format: yaml
  label: Aalto University Research Outputs API
  slug: aalto-research-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-research-outputs-api-openapi.yml
- filename: aalto-research-outputs-enhanced-api-openapi.yml
  format: yaml
  label: Aalto University Research Outputs Enhanced API
  slug: aalto-research-outputs-enhanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-research-outputs-enhanced-api-openapi.yml
- filename: aalto-reservations-api-openapi.yml
  format: yaml
  label: Aalto University Reservations API
  slug: aalto-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-reservations-api-openapi.yml
- filename: aalto-courseunitrealisations-deprecated-api-openapi.yml
  format: yaml
  label: Aalto University CourseUnitRealisations (Deprecated) API
  slug: aalto-courseunitrealisations-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-courseunitrealisations-deprecated-api-openapi.yml
- filename: aalto-cost-centers-api-openapi.yml
  format: yaml
  label: Aalto University Cost Centers API
  slug: aalto-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aalto/openapi/aalto-cost-centers-api-openapi.yml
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
  domain: aalto.fi
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 12 11:22:25 2027 GMT
  host: www.aalto.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 12:19:09 2027 GMT
  host: 3scale.apps.ocp4.aalto.fi
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 10:06:23 2027 GMT
  host: aaltodoc.aalto.fi
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aalto University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aalto University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aalto University
provider_slug: aalto
slug: aalto-domain-security
source_filename: aalto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aalto.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 11:22:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: 3scale.apps.ocp4.aalto.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 12:19:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aaltodoc.aalto.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:06:23 2027 GMT\n  hsts: false\ndomains:\n- domain: aalto.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aalto/security/aalto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Finland
- Europe
- Public Research University
- Research
- Research Data
- Open Data
- Linked Data
- Course Catalog
- Identity Federation
- Research Computing
- Library
- API Gateway
---
