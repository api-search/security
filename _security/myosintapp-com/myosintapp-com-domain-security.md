---
api_specs:
- filename: myosintapp-com-case-files-json-api-openapi.yml
  format: yaml
  label: MyOSINT Case Files.json API
  slug: myosintapp-com-case-files-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-case-files-json-api-openapi.yml
- filename: myosintapp-com-index-json-api-openapi.yml
  format: yaml
  label: MyOSINT Index.json API
  slug: myosintapp-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-index-json-api-openapi.yml
- filename: myosintapp-com-latest-json-api-openapi.yml
  format: yaml
  label: MyOSINT Latest.json API
  slug: myosintapp-com-latest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-latest-json-api-openapi.yml
- filename: myosintapp-com-stats-json-api-openapi.yml
  format: yaml
  label: MyOSINT Stats.json API
  slug: myosintapp-com-stats-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-stats-json-api-openapi.yml
- filename: myosintapp-com-breaches-api-openapi.yml
  format: yaml
  label: MyOSINT Breaches API
  slug: myosintapp-com-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-breaches-api-openapi.yml
- filename: myosintapp-com-breaches-json-api-openapi.yml
  format: yaml
  label: MyOSINT Breaches.json API
  slug: myosintapp-com-breaches-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myosintapp-com/openapi/myosintapp-com-breaches-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: myosintapp.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 17:48:13 2027 GMT
  host: www.myosintapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyOSINT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyOSINT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MyOSINT
provider_slug: myosintapp-com
slug: myosintapp-com-domain-security
source_filename: myosintapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.myosintapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:48:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: myosintapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myosintapp-com/security/myosintapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- OSINT
- Security
- Privacy
- Open Source
---
