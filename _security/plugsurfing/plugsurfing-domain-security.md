---
api_specs:
- filename: plugsurfing-charging-key-orders-api-openapi.yml
  format: yaml
  label: Plugsurfing Charging Key Orders API
  slug: plugsurfing-charging-key-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-charging-key-orders-api-openapi.yml
- filename: plugsurfing-charging-keys-api-openapi.yml
  format: yaml
  label: Plugsurfing Charging Keys API
  slug: plugsurfing-charging-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-charging-keys-api-openapi.yml
- filename: plugsurfing-drive-api-api-openapi.yml
  format: yaml
  label: Plugsurfing Drive API
  slug: plugsurfing-drive-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-drive-api-api-openapi.yml
- filename: plugsurfing-emp-charging-keys-api-openapi.yml
  format: yaml
  label: Plugsurfing EMP Charging Keys API
  slug: plugsurfing-emp-charging-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-emp-charging-keys-api-openapi.yml
- filename: plugsurfing-emp-fleets-api-openapi.yml
  format: yaml
  label: Plugsurfing EMP Fleets API
  slug: plugsurfing-emp-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-emp-fleets-api-openapi.yml
- filename: plugsurfing-emp-geosearch-api-openapi.yml
  format: yaml
  label: Plugsurfing EMP Geosearch API
  slug: plugsurfing-emp-geosearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-emp-geosearch-api-openapi.yml
- filename: plugsurfing-emp-orders-api-openapi.yml
  format: yaml
  label: Plugsurfing EMP Orders API
  slug: plugsurfing-emp-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-emp-orders-api-openapi.yml
- filename: plugsurfing-emp-sessions-api-openapi.yml
  format: yaml
  label: Plugsurfing EMP Sessions API
  slug: plugsurfing-emp-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-emp-sessions-api-openapi.yml
- filename: plugsurfing-geosearch-api-openapi.yml
  format: yaml
  label: Plugsurfing Geosearch API
  slug: plugsurfing-geosearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-geosearch-api-openapi.yml
- filename: plugsurfing-payment-options-api-openapi.yml
  format: yaml
  label: Plugsurfing Payment Options API
  slug: plugsurfing-payment-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-payment-options-api-openapi.yml
- filename: plugsurfing-remote-charging-api-openapi.yml
  format: yaml
  label: Plugsurfing Remote Charging API
  slug: plugsurfing-remote-charging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-remote-charging-api-openapi.yml
- filename: plugsurfing-sessions-api-openapi.yml
  format: yaml
  label: Plugsurfing Sessions API
  slug: plugsurfing-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-sessions-api-openapi.yml
- filename: plugsurfing-user-groups-api-openapi.yml
  format: yaml
  label: Plugsurfing User Groups API
  slug: plugsurfing-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-user-groups-api-openapi.yml
- filename: plugsurfing-users-api-openapi.yml
  format: yaml
  label: Plugsurfing Users API
  slug: plugsurfing-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-users-api-openapi.yml
- filename: plugsurfing-vouchers-api-openapi.yml
  format: yaml
  label: Plugsurfing Vouchers API
  slug: plugsurfing-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plugsurfing/openapi/plugsurfing-vouchers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plugsurfing.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 31 21:00:20 2027 GMT
  host: www.plugsurfing.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 10:28:09 2027 GMT
  host: developer.plugsurfing.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Plugsurfing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plugsurfing, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Plugsurfing
provider_slug: plugsurfing
slug: plugsurfing-domain-security
source_filename: plugsurfing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.plugsurfing.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:00:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.plugsurfing.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:28:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plugsurfing.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plugsurfing/security/plugsurfing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- EV Charging
- Roaming
- Europe
---
