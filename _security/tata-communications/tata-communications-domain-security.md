---
api_specs:
- filename: tata-communications-cdr-by-customer-message-id-api-openapi.yml
  format: yaml
  label: Tata Communications CDR by Customer Message Id API
  slug: tata-communications-cdr-by-customer-message-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tata-communications/openapi/tata-communications-cdr-by-customer-message-id-api-openapi.yml
- filename: tata-communications-destination-api-openapi.yml
  format: yaml
  label: Tata Communications Destination API
  slug: tata-communications-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tata-communications/openapi/tata-communications-destination-api-openapi.yml
- filename: tata-communications-number-intelligence-api-openapi.yml
  format: yaml
  label: Tata Communications Number Intelligence API
  slug: tata-communications-number-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tata-communications/openapi/tata-communications-number-intelligence-api-openapi.yml
- filename: tata-communications-report-api-openapi.yml
  format: yaml
  label: Tata Communications Report API
  slug: tata-communications-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tata-communications/openapi/tata-communications-report-api-openapi.yml
- filename: tata-communications-top-25-cdr-by-account-id-time-frame-api-openapi.yml
  format: yaml
  label: Tata Communications TOP 25 CDR by account Id & Time Frame API
  slug: tata-communications-top-25-cdr-by-account-id-time-frame-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tata-communications/openapi/tata-communications-top-25-cdr-by-account-id-time-frame-api-openapi.yml
- filename: tata-communications-sender-id-api-openapi.yml
  format: yaml
  label: Tata Communications Sender ID API
  slug: tata-communications-sender-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tata-communications/openapi/tata-communications-sender-id-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tatacommunications.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azure-api.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 08:37:01 2027 GMT
  host: www.tatacommunications.com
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
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: www.developer.move.tatacommunications.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 22:21:12 2027 GMT
  host: move-external-apim-prod.developer.azure-api.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tata Communications Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tata Communications, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tata Communications
provider_slug: tata-communications
slug: tata-communications-domain-security
source_filename: tata-communications-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tatacommunications.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:37:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.developer.move.tatacommunications.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: move-external-apim-prod.developer.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:21:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tatacommunications.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n\
  \  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azure-api.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tata-communications/security/tata-communications-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- India
- Wholesale Carrier
- CPaaS
- Messaging
- Voice
- IoT
- eSIM
- Number Intelligence
- Connectivity
- Subsea Cable
---
