---
api_specs:
- filename: bored-activities-api-openapi.yml
  format: yaml
  label: Bored API Activities API
  slug: bored-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bored/openapi/bored-activities-api-openapi.yml
- filename: bored-facts-api-openapi.yml
  format: yaml
  label: Bored API Facts API
  slug: bored-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bored/openapi/bored-facts-api-openapi.yml
- filename: bored-riddles-api-openapi.yml
  format: yaml
  label: Bored API Riddles API
  slug: bored-riddles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bored/openapi/bored-riddles-api-openapi.yml
- filename: bored-suggestions-api-openapi.yml
  format: yaml
  label: Bored API Suggestions API
  slug: bored-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bored/openapi/bored-suggestions-api-openapi.yml
- filename: bored-websites-api-openapi.yml
  format: yaml
  label: Bored API Websites API
  slug: bored-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bored/openapi/bored-websites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boredapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appbrewery.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 18:33:48 2027 GMT
  host: www.boredapi.com
  hsts: false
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
- cert_expires: Feb 15 02:26:47 2027 GMT
  host: bored-api.appbrewery.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Bored API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bored API, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Bored API
provider_slug: bored
slug: bored-domain-security
source_filename: bored-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.boredapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:33:48 2027 GMT\n  hsts: false\n- host: bored-api.appbrewery.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:26:47 2027 GMT\n  hsts: false\ndomains:\n- domain: boredapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: appbrewery.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bored/security/bored-domain-security.yml
summary_line: TLSv1.3
tags:
- Activities
- Boredom
- Community
- Development
- Discovery
- Education
- Facts
- Free
- MEVN
- No Auth
- Open Source
- Public APIs
- Recreation
- Riddles
- Suggestions
- Websites
---
