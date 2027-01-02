---
api_specs:
- filename: teledyne-technologies-alarms-api-openapi.yml
  format: yaml
  label: Teledyne Technologies Alarms API
  slug: teledyne-technologies-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teledyne-technologies/openapi/teledyne-technologies-alarms-api-openapi.yml
- filename: teledyne-technologies-images-api-openapi.yml
  format: yaml
  label: Teledyne Technologies Images API
  slug: teledyne-technologies-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teledyne-technologies/openapi/teledyne-technologies-images-api-openapi.yml
- filename: teledyne-technologies-measurements-api-openapi.yml
  format: yaml
  label: Teledyne Technologies Measurements API
  slug: teledyne-technologies-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teledyne-technologies/openapi/teledyne-technologies-measurements-api-openapi.yml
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
  domain: teledyne.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: teledynelecroy.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - slack
hosts:
- cert_expires: Jan 21 17:03:06 2027 GMT
  host: www.teledyne.com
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
- cert_expires: Feb 17 04:50:16 2027 GMT
  host: www.teledynelecroy.com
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
- cert_expires: Mar  8 05:02:56 2027 GMT
  host: www.teledyneimaging.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teledyne Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teledyne Technologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Teledyne Technologies
provider_slug: teledyne-technologies
slug: teledyne-technologies-domain-security
source_filename: teledyne-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.teledyne.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:03:06 2027 GMT\n  hsts: false\n- host: www.teledynelecroy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:50:16 2027 GMT\n  hsts: null\n- host: www.teledyneimaging.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  8 05:02:56 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: teledyne.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: teledynelecroy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teledyne-technologies/security/teledyne-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Aerospace
- Defense
- Digital Imaging
- Instrumentation
- Thermal Imaging
- Test and Measurement
- Fortune 500
---
