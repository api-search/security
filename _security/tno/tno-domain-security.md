---
api_specs:
- filename: tno-ker-api-openapi.yml
  format: yaml
  label: TNO Ker API
  slug: tno-ker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-ker-api-openapi.yml
- filename: tno-knowledge-interaction-life-cycle-api-openapi.yml
  format: yaml
  label: TNO knowledge interaction life cycle API
  slug: tno-knowledge-interaction-life-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-knowledge-interaction-life-cycle-api-openapi.yml
- filename: tno-proactive-api-openapi.yml
  format: yaml
  label: TNO Proactive API
  slug: tno-proactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-proactive-api-openapi.yml
- filename: tno-reactive-api-openapi.yml
  format: yaml
  label: TNO Reactive API
  slug: tno-reactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-reactive-api-openapi.yml
- filename: tno-smart-connector-lease-api-openapi.yml
  format: yaml
  label: TNO smart connector lease API
  slug: tno-smart-connector-lease-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-smart-connector-lease-api-openapi.yml
- filename: tno-smart-connector-life-cycle-api-openapi.yml
  format: yaml
  label: TNO smart connector life cycle API
  slug: tno-smart-connector-life-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-smart-connector-life-cycle-api-openapi.yml
- filename: tno-version-info-api-openapi.yml
  format: yaml
  label: TNO version info API
  slug: tno-version-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tno/openapi/tno-version-info-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "globalsign.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 iodef "mailto:beheer-tno-netwerk@tno.nl"
  - 0 issue "harica.gr"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tno.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: knowledge-engine.eu
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 10 15:04:43 2027 GMT
  host: www.tno.nl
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
- cert_expires: Feb 25 19:23:55 2027 GMT
  host: docs.knowledge-engine.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TNO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TNO, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: TNO
provider_slug: tno
slug: tno-domain-security
source_filename: tno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tno.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 15:04:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.knowledge-engine.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:23:55 2027 GMT\n  hsts: false\ndomains:\n- domain: tno.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 iodef \"mailto:beheer-tno-netwerk@tno.nl\"\n  - 0 issue \"harica.gr\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: knowledge-engine.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tno/security/tno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Research
- Netherlands
- Interoperability
- Semantic Web
- Multi-Party Computation
- Quantum Computing
- Open Source
---
