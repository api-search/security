---
api_specs:
- filename: capillary-technologies-events-api-openapi.yml
  format: yaml
  label: Capillary Technologies Events API
  slug: capillary-technologies-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capillary-technologies/openapi/capillary-technologies-events-api-openapi.yml
- filename: capillary-technologies-simulation-api-openapi.yml
  format: yaml
  label: Capillary Technologies Simulation API
  slug: capillary-technologies-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capillary-technologies/openapi/capillary-technologies-simulation-api-openapi.yml
- filename: capillary-technologies-webhooks-api-openapi.yml
  format: yaml
  label: Capillary Technologies Webhooks API
  slug: capillary-technologies-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capillary-technologies/openapi/capillary-technologies-webhooks-api-openapi.yml
- filename: capillary-technologies-x-api-openapi.yml
  format: yaml
  label: Capillary Technologies X API
  slug: capillary-technologies-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capillary-technologies/openapi/capillary-technologies-x-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: capillarytech.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 17:25:01 2027 GMT
  host: www.capillarytech.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:35:32 2027 GMT
  host: docs.capillarytech.com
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
- cert_expires: Jan 17 13:49:03 2027 GMT
  host: eu.api.capillarytech.com
  hsts: null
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
name: Capillary Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capillary Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Capillary Technologies
provider_slug: capillary-technologies
slug: capillary-technologies-domain-security
source_filename: capillary-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capillarytech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:25:01 2027 GMT\n  hsts: null\n- host: docs.capillarytech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:35:32 2027 GMT\n  hsts: null\n- host: eu.api.capillarytech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:49:03 2027 GMT\n  hsts: null\ndomains:\n- domain: capillarytech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capillary-technologies/security/capillary-technologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Loyalty
- Marketing
- Software-as-a-Service
- Enterprise
- Customer Engagement
---
