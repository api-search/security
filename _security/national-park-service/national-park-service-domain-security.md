---
api_specs:
- filename: national-park-service-activities-api-openapi.yml
  format: yaml
  label: National Park Service Activities API
  slug: national-park-service-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-activities-api-openapi.yml
- filename: national-park-service-alerts-api-openapi.yml
  format: yaml
  label: National Park Service Alerts API
  slug: national-park-service-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-alerts-api-openapi.yml
- filename: national-park-service-articles-api-openapi.yml
  format: yaml
  label: National Park Service Articles API
  slug: national-park-service-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-articles-api-openapi.yml
- filename: national-park-service-campgrounds-api-openapi.yml
  format: yaml
  label: National Park Service Campgrounds API
  slug: national-park-service-campgrounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-campgrounds-api-openapi.yml
- filename: national-park-service-events-api-openapi.yml
  format: yaml
  label: National Park Service Events API
  slug: national-park-service-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-events-api-openapi.yml
- filename: national-park-service-parks-api-openapi.yml
  format: yaml
  label: National Park Service Parks API
  slug: national-park-service-parks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-parks-api-openapi.yml
- filename: national-park-service-people-api-openapi.yml
  format: yaml
  label: National Park Service People API
  slug: national-park-service-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-people-api-openapi.yml
- filename: national-park-service-places-api-openapi.yml
  format: yaml
  label: National Park Service Places API
  slug: national-park-service-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-places-api-openapi.yml
- filename: national-park-service-topics-api-openapi.yml
  format: yaml
  label: National Park Service Topics API
  slug: national-park-service-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-topics-api-openapi.yml
- filename: national-park-service-news-releases-api-openapi.yml
  format: yaml
  label: National Park Service News Releases API
  slug: national-park-service-news-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-news-releases-api-openapi.yml
- filename: national-park-service-visitor-centers-api-openapi.yml
  format: yaml
  label: National Park Service Visitor Centers API
  slug: national-park-service-visitor-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-park-service/openapi/national-park-service-visitor-centers-api-openapi.yml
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
  domain: nps.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - microsoft
  - openai
hosts:
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: www.nps.gov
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
- cert_expires: Feb 23 17:21:20 2027 GMT
  host: developer.nps.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: National Park Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Park Service, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Park Service
provider_slug: national-park-service
slug: national-park-service-domain-security
source_filename: national-park-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nps.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.nps.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:21:20 2027 GMT\n  hsts: null\ndomains:\n- domain: nps.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-park-service/security/national-park-service-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Conservation
- Federal Government
- Parks
---
