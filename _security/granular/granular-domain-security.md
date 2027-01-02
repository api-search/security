---
api_specs:
- filename: granular-activities-api-openapi.yml
  format: yaml
  label: Granular (Corteva Agriscience) Activities API
  slug: granular-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granular/openapi/granular-activities-api-openapi.yml
- filename: granular-crops-api-openapi.yml
  format: yaml
  label: Granular (Corteva Agriscience) Crops API
  slug: granular-crops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granular/openapi/granular-crops-api-openapi.yml
- filename: granular-farms-api-openapi.yml
  format: yaml
  label: Granular (Corteva Agriscience) Farms API
  slug: granular-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granular/openapi/granular-farms-api-openapi.yml
- filename: granular-fields-api-openapi.yml
  format: yaml
  label: Granular (Corteva Agriscience) Fields API
  slug: granular-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granular/openapi/granular-fields-api-openapi.yml
- filename: granular-financials-api-openapi.yml
  format: yaml
  label: Granular (Corteva Agriscience) Financials API
  slug: granular-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granular/openapi/granular-financials-api-openapi.yml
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
  domain: granular.ag
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- host: granular.ag
  https: false
  https_record:
    present: false
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: us.app.granular.ag
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.granular.ag
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Granular (Corteva Agriscience) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Granular (Corteva Agriscience), probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Granular (Corteva Agriscience)
provider_slug: granular
slug: granular-domain-security
source_filename: granular-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: granular.ag\n  https_record:\n    present: false\n  https: false\n- host: us.app.granular.ag\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\n- host: api.granular.ag\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: granular.ag\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/granular/security/granular-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Farm Management
- Finance
- Crop Planning
- Agronomy
- AgTech
---
