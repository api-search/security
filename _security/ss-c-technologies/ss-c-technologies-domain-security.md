---
api_specs:
- filename: ss-c-technologies-marketdataservice-api-openapi.yml
  format: yaml
  label: SS&C Technologies Market Data Service API
  slug: ss-c-technologies-marketdataservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ss-c-technologies/openapi/ss-c-technologies-marketdataservice-api-openapi.yml
- filename: ss-c-technologies-submitorderservice-api-openapi.yml
  format: yaml
  label: SS&C Technologies Submit Order Service API
  slug: ss-c-technologies-submitorderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ss-c-technologies/openapi/ss-c-technologies-submitorderservice-api-openapi.yml
- filename: ss-c-technologies-userservices-api-openapi.yml
  format: yaml
  label: SS&C Technologies User Services API
  slug: ss-c-technologies-userservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ss-c-technologies/openapi/ss-c-technologies-userservices-api-openapi.yml
- filename: ss-c-technologies-xapiserver-api-openapi.yml
  format: yaml
  label: SS&C Technologies XAPI Server API
  slug: ss-c-technologies-xapiserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ss-c-technologies/openapi/ss-c-technologies-xapiserver-api-openapi.yml
- filename: ss-c-technologies-utility-services-api-openapi.yml
  format: yaml
  label: SS&C Technologies Utility Services API
  slug: ss-c-technologies-utility-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ss-c-technologies/openapi/ss-c-technologies-utility-services-api-openapi.yml
description: ''
domains:
- bimi: false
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
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ssctech.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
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
  domain: ssnc.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 11:45:25 2027 GMT
  host: www.ssctech.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  2 17:08:38 2027 GMT
  host: developer.ssctech.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 02:41:46 2027 GMT
  host: apim.ssnc.cloud
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SS&C Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SS&C Technologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SS&C Technologies
provider_slug: ss-c-technologies
slug: ss-c-technologies-domain-security
source_filename: ss-c-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ssctech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:45:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.ssctech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:08:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: apim.ssnc.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 02:41:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ssctech.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ssnc.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ss-c-technologies/security/ss-c-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Investment Management
- Fund Administration
- Wealth Management
- Execution Management
- Order Management
- Market Data
- Trading
- gRPC
- Enterprise Software
---
