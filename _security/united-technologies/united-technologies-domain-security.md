---
api_specs:
- filename: united-technologies-flights-api-openapi.yml
  format: yaml
  label: United Technologies Flights API
  slug: united-technologies-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-technologies/openapi/united-technologies-flights-api-openapi.yml
- filename: united-technologies-messages-api-openapi.yml
  format: yaml
  label: United Technologies Messages API
  slug: united-technologies-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-technologies/openapi/united-technologies-messages-api-openapi.yml
- filename: united-technologies-weather-api-openapi.yml
  format: yaml
  label: United Technologies Weather API
  slug: united-technologies-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-technologies/openapi/united-technologies-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuemail "digicert.com"
  - 0 issuemail "sectigo.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rtx.com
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
  - docusign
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
  domain: collinsaerospace.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 11:24:34 2027 GMT
  host: www.rtx.com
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
- cert_expires: Feb  2 05:03:18 2027 GMT
  host: arinconline.collinsaerospace.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.arinconline.collinsaerospace.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: United Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United Technologies, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: United Technologies
provider_slug: united-technologies
slug: united-technologies-domain-security
source_filename: united-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rtx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:24:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: arinconline.collinsaerospace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: api.arinconline.collinsaerospace.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rtx.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuemail \"digicert.com\"\n  - 0 issuemail \"sectigo.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: collinsaerospace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-technologies/security/united-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Aerospace
- Defense
- Aviation
- Manufacturing
- Connectivity
- Fortune 100
---
