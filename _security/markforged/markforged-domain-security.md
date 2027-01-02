---
api_specs:
- filename: markforged-builds-api-openapi.yml
  format: yaml
  label: Markforged Builds API
  slug: markforged-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markforged/openapi/markforged-builds-api-openapi.yml
- filename: markforged-devices-api-openapi.yml
  format: yaml
  label: Markforged Devices API
  slug: markforged-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markforged/openapi/markforged-devices-api-openapi.yml
- filename: markforged-organizations-api-openapi.yml
  format: yaml
  label: Markforged Organizations API
  slug: markforged-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markforged/openapi/markforged-organizations-api-openapi.yml
- filename: markforged-parts-api-openapi.yml
  format: yaml
  label: Markforged Parts API
  slug: markforged-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markforged/openapi/markforged-parts-api-openapi.yml
- filename: markforged-print-jobs-api-openapi.yml
  format: yaml
  label: Markforged Print Jobs API
  slug: markforged-print-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markforged/openapi/markforged-print-jobs-api-openapi.yml
- filename: markforged-printed-parts-api-openapi.yml
  format: yaml
  label: Markforged Printed Parts API
  slug: markforged-printed-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markforged/openapi/markforged-printed-parts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:devops+caa@markforged.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: markforged.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "starfieldtech.com"
  - 0 iodef "mailto:devops+caa@markforged.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eiger.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 18 17:58:25 2027 GMT
  host: markforged.com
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
- cert_expires: Apr  5 15:34:19 2027 GMT
  host: www.eiger.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Markforged Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Markforged, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Markforged
provider_slug: markforged
slug: markforged-domain-security
source_filename: markforged-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: markforged.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 17:58:25 2027 GMT\n  hsts: null\n- host: www.eiger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 15:34:19 2027 GMT\n  hsts: null\ndomains:\n- domain: markforged.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:devops+caa@markforged.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: eiger.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"starfieldtech.com\"\n  - 0 iodef \"mailto:devops+caa@markforged.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/markforged/security/markforged-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- 3D Printing
- Industrial
- Eiger
- Fleet Management
---
