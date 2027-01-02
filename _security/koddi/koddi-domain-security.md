---
api_specs:
- filename: koddi-ad-groups-api-openapi.yml
  format: yaml
  label: Koddi Ad Groups API
  slug: koddi-ad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-ad-groups-api-openapi.yml
- filename: koddi-auction-engine-api-openapi.yml
  format: yaml
  label: Koddi Auction Engine API
  slug: koddi-auction-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-auction-engine-api-openapi.yml
- filename: koddi-creative-associations-api-openapi.yml
  format: yaml
  label: Koddi Creative Associations API
  slug: koddi-creative-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-creative-associations-api-openapi.yml
- filename: koddi-creatives-api-openapi.yml
  format: yaml
  label: Koddi Creatives API
  slug: koddi-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-creatives-api-openapi.yml
- filename: koddi-event-collection-api-openapi.yml
  format: yaml
  label: Koddi Event Collection API
  slug: koddi-event-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-event-collection-api-openapi.yml
- filename: koddi-events-api-openapi.yml
  format: yaml
  label: Koddi Events API
  slug: koddi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-events-api-openapi.yml
- filename: koddi-funds-api-openapi.yml
  format: yaml
  label: Koddi Funds API
  slug: koddi-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-funds-api-openapi.yml
- filename: koddi-member-groups-api-openapi.yml
  format: yaml
  label: Koddi Member Groups API
  slug: koddi-member-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-member-groups-api-openapi.yml
- filename: koddi-report-api-openapi.yml
  format: yaml
  label: Koddi Report API
  slug: koddi-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-report-api-openapi.yml
- filename: koddi-session-api-openapi.yml
  format: yaml
  label: Koddi Session API
  slug: koddi-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-session-api-openapi.yml
- filename: koddi-targetings-api-openapi.yml
  format: yaml
  label: Koddi Targetings API
  slug: koddi-targetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-targetings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: koddi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - dropbox
  - google
  - microsoft
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: koddi.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 22:43:29 2027 GMT
  host: koddi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 08:36:27 2027 GMT
  host: developers.koddi.com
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
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: koddi.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Koddi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Koddi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Koddi
provider_slug: koddi
slug: koddi-domain-security
source_filename: koddi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: koddi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:43:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.koddi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:36:27 2027 GMT\n  hsts: null\n- host: koddi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: koddi.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: koddi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/koddi/security/koddi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Commerce Media
- Advertising
- Artificial Intelligence
- Retail
- Marketing
---
