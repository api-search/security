---
api_specs:
- filename: spacex-api-capsules-api-openapi.yml
  format: yaml
  label: SpaceX API Capsules API
  slug: spacex-api-capsules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-capsules-api-openapi.yml
- filename: spacex-api-cores-api-openapi.yml
  format: yaml
  label: SpaceX API Cores API
  slug: spacex-api-cores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-cores-api-openapi.yml
- filename: spacex-api-crew-api-openapi.yml
  format: yaml
  label: SpaceX API Crew API
  slug: spacex-api-crew-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-crew-api-openapi.yml
- filename: spacex-api-landing-pads-api-openapi.yml
  format: yaml
  label: SpaceX API Landing Pads API
  slug: spacex-api-landing-pads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-landing-pads-api-openapi.yml
- filename: spacex-api-launches-api-openapi.yml
  format: yaml
  label: SpaceX API Launches API
  slug: spacex-api-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-launches-api-openapi.yml
- filename: spacex-api-launchpads-api-openapi.yml
  format: yaml
  label: SpaceX API Launchpads API
  slug: spacex-api-launchpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-launchpads-api-openapi.yml
- filename: spacex-api-payloads-api-openapi.yml
  format: yaml
  label: SpaceX API Payloads API
  slug: spacex-api-payloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-payloads-api-openapi.yml
- filename: spacex-api-roadster-api-openapi.yml
  format: yaml
  label: SpaceX API Roadster API
  slug: spacex-api-roadster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-roadster-api-openapi.yml
- filename: spacex-api-rockets-api-openapi.yml
  format: yaml
  label: SpaceX API Rockets API
  slug: spacex-api-rockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-rockets-api-openapi.yml
- filename: spacex-api-ships-api-openapi.yml
  format: yaml
  label: SpaceX API Ships API
  slug: spacex-api-ships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-ships-api-openapi.yml
- filename: spacex-api-starlink-api-openapi.yml
  format: yaml
  label: SpaceX API Starlink API
  slug: spacex-api-starlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex-api/openapi/spacex-api-starlink-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spacex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spacexdata.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Mar  7 19:36:26 2027 GMT
  host: www.spacex.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  1 06:50:14 2027 GMT
  host: api.spacexdata.com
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
name: SpaceX API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpaceX API, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SpaceX API
provider_slug: spacex-api
slug: spacex-api-domain-security
source_filename: spacex-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spacex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:36:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spacexdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:50:14 2027 GMT\n  hsts: null\ndomains:\n- domain: spacex.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: spacexdata.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spacex-api/security/spacex-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Space
- Aerospace
- Launches
- SpaceX
- Rockets
- Satellite
---
