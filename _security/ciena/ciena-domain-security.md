---
api_specs:
- filename: ciena-alarms-api-openapi.yml
  format: yaml
  label: Ciena Alarms API
  slug: ciena-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciena/openapi/ciena-alarms-api-openapi.yml
- filename: ciena-performance-api-openapi.yml
  format: yaml
  label: Ciena Performance API
  slug: ciena-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciena/openapi/ciena-performance-api-openapi.yml
- filename: ciena-services-api-openapi.yml
  format: yaml
  label: Ciena Services API
  slug: ciena-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciena/openapi/ciena-services-api-openapi.yml
- filename: ciena-topology-api-openapi.yml
  format: yaml
  label: Ciena Topology API
  slug: ciena-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciena/openapi/ciena-topology-api-openapi.yml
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
  domain: ciena.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blueplanet.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - facebook
  - google
  - miro
hosts:
- cert_expires: Jan 26 20:03:44 2027 GMT
  host: www.ciena.com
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.blueplanet.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  7 14:43:43 2027 GMT
  host: software.ciena.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ciena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ciena, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ciena
provider_slug: ciena
slug: ciena-domain-security
source_filename: ciena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ciena.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 20:03:44 2027 GMT\n  hsts: null\n- host: developer.blueplanet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\n- host: software.ciena.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 14:43:43 2027 GMT\n  hsts: null\ndomains:\n- domain: ciena.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  -\
  \ miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: blueplanet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - facebook\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ciena/security/ciena-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- MEF
- NETCONF
- Network Automation
- Network Management
- Optical
- RESTCONF
- SDN
- Telecommunications
- TM Forum
- Fortune 1000
---
