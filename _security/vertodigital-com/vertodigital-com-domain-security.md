---
api_specs:
- filename: vertodigital-com-case-studies-api-openapi.yml
  format: yaml
  label: VertoDigital Case Studies API
  slug: vertodigital-com-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-case-studies-api-openapi.yml
- filename: vertodigital-com-contact-api-openapi.yml
  format: yaml
  label: VertoDigital Contact API
  slug: vertodigital-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-contact-api-openapi.yml
- filename: vertodigital-com-meta-api-openapi.yml
  format: yaml
  label: VertoDigital Meta API
  slug: vertodigital-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-meta-api-openapi.yml
- filename: vertodigital-com-readiness-api-openapi.yml
  format: yaml
  label: VertoDigital Readiness API
  slug: vertodigital-com-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-readiness-api-openapi.yml
- filename: vertodigital-com-sandbox-api-openapi.yml
  format: yaml
  label: VertoDigital Sandbox API
  slug: vertodigital-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertodigital-com/openapi/vertodigital-com-sandbox-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: .
    published: true
  dnssec: true
  dnssec_validated: true
  domain: vertodigital.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Feb 27 03:15:20 2027 GMT
  host: vertodigital.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VertoDigital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VertoDigital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: VertoDigital
provider_slug: vertodigital-com
slug: vertodigital-com-domain-security
source_filename: vertodigital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vertodigital.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:15:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vertodigital.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target:\
  \ .\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vertodigital-com/security/vertodigital-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Marketing
- B2B
- Artificial Intelligence
- Tech
- Agency
---
