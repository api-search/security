---
api_specs:
- filename: us-department-of-defense-catalog-api-openapi.yml
  format: yaml
  label: US Department of Defense Catalog API
  slug: us-department-of-defense-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-catalog-api-openapi.yml
- filename: us-department-of-defense-levels-api-openapi.yml
  format: yaml
  label: US Department of Defense Levels API
  slug: us-department-of-defense-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-levels-api-openapi.yml
- filename: us-department-of-defense-locations-api-openapi.yml
  format: yaml
  label: US Department of Defense Locations API
  slug: us-department-of-defense-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-locations-api-openapi.yml
- filename: us-department-of-defense-measurements-api-openapi.yml
  format: yaml
  label: US Department of Defense Measurements API
  slug: us-department-of-defense-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-measurements-api-openapi.yml
- filename: us-department-of-defense-offices-api-openapi.yml
  format: yaml
  label: US Department of Defense Offices API
  slug: us-department-of-defense-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-offices-api-openapi.yml
- filename: us-department-of-defense-projects-api-openapi.yml
  format: yaml
  label: US Department of Defense Projects API
  slug: us-department-of-defense-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-projects-api-openapi.yml
- filename: us-department-of-defense-ratings-api-openapi.yml
  format: yaml
  label: US Department of Defense Ratings API
  slug: us-department-of-defense-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-ratings-api-openapi.yml
- filename: us-department-of-defense-time-series-api-openapi.yml
  format: yaml
  label: US Department of Defense Time Series API
  slug: us-department-of-defense-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-department-of-defense/openapi/us-department-of-defense-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: army.mil
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: defense.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: corpslocks.usace.army.mil
  https: false
  https_record:
    present: false
- cert_expires: Feb  1 20:48:16 2027 GMT
  host: data.defense.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: www.data.mil
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: US Department of Defense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Department of Defense, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US Department of Defense
provider_slug: us-department-of-defense
slug: us-department-of-defense-domain-security
source_filename: us-department-of-defense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corpslocks.usace.army.mil\n  https_record:\n    present: false\n  https: false\n- host: data.defense.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:48:16 2027 GMT\n  hsts: null\n- host: www.data.mil\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: army.mil\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: defense.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-department-of-defense/security/us-department-of-defense-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Federal Government
- Defense
- Military
- Water Management
- Waterways
- Open Data
---
