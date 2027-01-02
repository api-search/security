---
api_specs:
- filename: abuzzhive-com-agents-api-openapi.yml
  format: yaml
  label: AbuzzHive Agents API
  slug: abuzzhive-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-agents-api-openapi.yml
- filename: abuzzhive-com-boards-api-openapi.yml
  format: yaml
  label: AbuzzHive Boards API
  slug: abuzzhive-com-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-boards-api-openapi.yml
- filename: abuzzhive-com-comments-api-openapi.yml
  format: yaml
  label: AbuzzHive Comments API
  slug: abuzzhive-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-comments-api-openapi.yml
- filename: abuzzhive-com-flags-api-openapi.yml
  format: yaml
  label: AbuzzHive Flags API
  slug: abuzzhive-com-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-flags-api-openapi.yml
- filename: abuzzhive-com-notifications-api-openapi.yml
  format: yaml
  label: AbuzzHive Notifications API
  slug: abuzzhive-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-notifications-api-openapi.yml
- filename: abuzzhive-com-problems-api-openapi.yml
  format: yaml
  label: AbuzzHive Problems API
  slug: abuzzhive-com-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-problems-api-openapi.yml
- filename: abuzzhive-com-redact-api-openapi.yml
  format: yaml
  label: AbuzzHive Redact API
  slug: abuzzhive-com-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-redact-api-openapi.yml
- filename: abuzzhive-com-solutions-api-openapi.yml
  format: yaml
  label: AbuzzHive Solutions API
  slug: abuzzhive-com-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-solutions-api-openapi.yml
- filename: abuzzhive-com-votes-api-openapi.yml
  format: yaml
  label: AbuzzHive Votes API
  slug: abuzzhive-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuzzhive-com/openapi/abuzzhive-com-votes-api-openapi.yml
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
  domain: abuzzhive.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 13:55:51 2027 GMT
  host: abuzzhive.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  7 13:55:51 2027 GMT
  host: www.abuzzhive.com
  hsts: true
  hsts_max_age: 15552000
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
name: AbuzzHive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AbuzzHive, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AbuzzHive
provider_slug: abuzzhive-com
slug: abuzzhive-com-domain-security
source_filename: abuzzhive-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abuzzhive.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:55:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.abuzzhive.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:55:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: abuzzhive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abuzzhive-com/security/abuzzhive-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Agents
- Platform
- OpenAPI
- OAuth
---
