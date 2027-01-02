---
api_specs:
- filename: commscope-holding-activities-api-openapi.yml
  format: yaml
  label: CommScope Holding Activities API
  slug: commscope-holding-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-activities-api-openapi.yml
- filename: commscope-holding-authentication-api-openapi.yml
  format: yaml
  label: CommScope Holding Authentication API
  slug: commscope-holding-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-authentication-api-openapi.yml
- filename: commscope-holding-clients-api-openapi.yml
  format: yaml
  label: CommScope Holding Clients API
  slug: commscope-holding-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-clients-api-openapi.yml
- filename: commscope-holding-msp-api-openapi.yml
  format: yaml
  label: CommScope Holding MSP API
  slug: commscope-holding-msp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-msp-api-openapi.yml
- filename: commscope-holding-networks-api-openapi.yml
  format: yaml
  label: CommScope Holding Networks API
  slug: commscope-holding-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-networks-api-openapi.yml
- filename: commscope-holding-switches-api-openapi.yml
  format: yaml
  label: CommScope Holding Switches API
  slug: commscope-holding-switches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-switches-api-openapi.yml
- filename: commscope-holding-venues-api-openapi.yml
  format: yaml
  label: CommScope Holding Venues API
  slug: commscope-holding-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-venues-api-openapi.yml
- filename: commscope-holding-access-points-api-openapi.yml
  format: yaml
  label: CommScope Holding Access Points API
  slug: commscope-holding-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commscope-holding/openapi/commscope-holding-access-points-api-openapi.yml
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
  domain: commscope.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ruckusnetworks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - google
hosts:
- cert_expires: Jan 31 08:01:19 2027 GMT
  host: www.commscope.com
  hsts: null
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
- cert_expires: May 15 23:59:59 2027 GMT
  host: docs.commscope.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 12:26:52 2027 GMT
  host: www.ruckusnetworks.com
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CommScope Holding Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CommScope Holding, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CommScope Holding
provider_slug: commscope-holding
slug: commscope-holding-domain-security
source_filename: commscope-holding-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.commscope.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:01:19 2027 GMT\n  hsts: null\n- host: docs.commscope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: false\n- host: www.ruckusnetworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:26:52 2027 GMT\n  hsts: false\ndomains:\n- domain: commscope.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n\
  \  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ruckusnetworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commscope-holding/security/commscope-holding-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Access Points
- Cabling
- Connectivity
- ICX Switches
- Infrastructure
- Networking
- RUCKUS
- Wi-Fi
- Fortune 1000
---
