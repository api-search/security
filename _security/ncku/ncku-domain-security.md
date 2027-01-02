---
api_specs:
- filename: ncku-activities-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Activities API
  slug: ncku-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-activities-api-openapi.yml
- filename: ncku-client-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Client Prefixes API
  slug: ncku-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-client-prefixes-api-openapi.yml
- filename: ncku-clients-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Clients API
  slug: ncku-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-clients-api-openapi.yml
- filename: ncku-credentials-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Credentials API
  slug: ncku-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-credentials-api-openapi.yml
- filename: ncku-doi-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Doi API
  slug: ncku-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-doi-api-openapi.yml
- filename: ncku-dois-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Dois API
  slug: ncku-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-dois-api-openapi.yml
- filename: ncku-events-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Events API
  slug: ncku-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-events-api-openapi.yml
- filename: ncku-heartbeat-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Heartbeat API
  slug: ncku-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-heartbeat-api-openapi.yml
- filename: ncku-media-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Media API
  slug: ncku-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-media-api-openapi.yml
- filename: ncku-metadata-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Metadata API
  slug: ncku-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-metadata-api-openapi.yml
- filename: ncku-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Prefixes API
  slug: ncku-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-prefixes-api-openapi.yml
- filename: ncku-provider-prefixes-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Provider Prefixes API
  slug: ncku-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-provider-prefixes-api-openapi.yml
- filename: ncku-providers-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Providers API
  slug: ncku-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-providers-api-openapi.yml
- filename: ncku-reports-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Reports API
  slug: ncku-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-reports-api-openapi.yml
- filename: ncku-repositories-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Repositories API
  slug: ncku-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-repositories-api-openapi.yml
- filename: ncku-usage-tracker-api-openapi.yml
  format: yaml
  label: National Cheng Kung University Usage Tracker API
  slug: ncku-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncku/openapi/ncku-usage-tracker-api-openapi.yml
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
  domain: ncku.edu.tw
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exlibrisgroup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: web.ncku.edu.tw
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 15:59:59 2027 GMT
  host: data.ncku.edu.tw
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: ncku.primo.exlibrisgroup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Cheng Kung University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Cheng Kung University, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: National Cheng Kung University
provider_slug: ncku
slug: ncku-domain-security
source_filename: ncku-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: web.ncku.edu.tw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: null\n- host: data.ncku.edu.tw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 15:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ncku.primo.exlibrisgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ncku.edu.tw\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: exlibrisgroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ncku/security/ncku-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Taiwan
- Asia
- Public Research University
- Open Data
- CKAN
- Research Data
- Library
- Course Catalog
- Institutional Repository
---
