---
api_specs:
- filename: buckheadenergy-com-counties-api-openapi.yml
  format: yaml
  label: Buckhead Energy Counties API
  slug: buckheadenergy-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-counties-api-openapi.yml
- filename: buckheadenergy-com-encyclopedia-api-openapi.yml
  format: yaml
  label: Buckhead Energy Encyclopedia API
  slug: buckheadenergy-com-encyclopedia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-encyclopedia-api-openapi.yml
- filename: buckheadenergy-com-formations-api-openapi.yml
  format: yaml
  label: Buckhead Energy Formations API
  slug: buckheadenergy-com-formations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-formations-api-openapi.yml
- filename: buckheadenergy-com-operator-county-api-openapi.yml
  format: yaml
  label: Buckhead Energy Operator County API
  slug: buckheadenergy-com-operator-county-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-operator-county-api-openapi.yml
- filename: buckheadenergy-com-operators-api-openapi.yml
  format: yaml
  label: Buckhead Energy Operators API
  slug: buckheadenergy-com-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-operators-api-openapi.yml
- filename: buckheadenergy-com-payors-api-openapi.yml
  format: yaml
  label: Buckhead Energy Payors API
  slug: buckheadenergy-com-payors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-payors-api-openapi.yml
- filename: buckheadenergy-com-state-api-openapi.yml
  format: yaml
  label: Buckhead Energy State API
  slug: buckheadenergy-com-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckheadenergy-com/openapi/buckheadenergy-com-state-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "pki.goog"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@buckheadenergy.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buckheadenergy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 23:31:21 2027 GMT
  host: buckheadenergy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 17:41:31 2027 GMT
  host: www.buckheadenergy.com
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
name: Buckhead Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buckhead Energy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Buckhead Energy
provider_slug: buckheadenergy-com
slug: buckheadenergy-com-domain-security
source_filename: buckheadenergy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buckheadenergy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:31:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.buckheadenergy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 17:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: buckheadenergy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@buckheadenergy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buckheadenergy-com/security/buckheadenergy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Mineral Rights
- Oil and Gas
- Real Estate
- Texas
---
