---
api_specs:
- filename: nhtsa-crash-api-cases-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Cases API
  slug: nhtsa-crash-api-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-cases-api-openapi.yml
- filename: nhtsa-crash-api-crashes-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Crashes API
  slug: nhtsa-crash-api-crashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-crashes-api-openapi.yml
- filename: nhtsa-crash-api-fars-api-openapi.yml
  format: yaml
  label: NHTSA Crash API FARS API
  slug: nhtsa-crash-api-fars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-fars-api-openapi.yml
- filename: nhtsa-crash-api-childseats-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Child Seats API
  slug: nhtsa-crash-api-childseats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-childseats-api-openapi.yml
- filename: nhtsa-crash-api-equipment-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Equipment API
  slug: nhtsa-crash-api-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-equipment-api-openapi.yml
- filename: nhtsa-crash-api-ewr-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Ewr API
  slug: nhtsa-crash-api-ewr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-ewr-api-openapi.yml
- filename: nhtsa-crash-api-foreigncampaigns-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Foreign Campaigns API
  slug: nhtsa-crash-api-foreigncampaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-foreigncampaigns-api-openapi.yml
- filename: nhtsa-crash-api-safetyissues-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Safety Issues API
  slug: nhtsa-crash-api-safetyissues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-safetyissues-api-openapi.yml
- filename: nhtsa-crash-api-tires-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Tires API
  slug: nhtsa-crash-api-tires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-tires-api-openapi.yml
- filename: nhtsa-crash-api-vehicles-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Vehicles API
  slug: nhtsa-crash-api-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-vehicles-api-openapi.yml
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
  domain: nhtsa.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dot.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: www.nhtsa.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: crashviewer.nhtsa.dot.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NHTSA Crash API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NHTSA Crash API, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NHTSA Crash API
provider_slug: nhtsa-crash-api
slug: nhtsa-crash-api-domain-security
source_filename: nhtsa-crash-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhtsa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: null\n- host: crashviewer.nhtsa.dot.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nhtsa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dot.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nhtsa-crash-api/security/nhtsa-crash-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Crash Data
- Government
- NHTSA
- Traffic Safety
- Transportation
---
