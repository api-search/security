---
api_specs:
- filename: creativefabrica-generations-api-openapi.yml
  format: yaml
  label: Creative Fabrica Generations API
  slug: creativefabrica-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-generations-api-openapi.yml
- filename: creativefabrica-models-api-openapi.yml
  format: yaml
  label: Creative Fabrica Models API
  slug: creativefabrica-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-models-api-openapi.yml
- filename: creativefabrica-presets-api-openapi.yml
  format: yaml
  label: Creative Fabrica Presets API
  slug: creativefabrica-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-presets-api-openapi.yml
- filename: creativefabrica-voices-api-openapi.yml
  format: yaml
  label: Creative Fabrica Voices API
  slug: creativefabrica-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-voices-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: creativefabrica.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: idea.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Mar  7 16:41:39 2027 GMT
  host: www.creativefabrica.com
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
- cert_expires: Feb 15 10:31:17 2027 GMT
  host: www.idea.ai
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
- cert_expires: Feb 15 10:31:17 2027 GMT
  host: mcp.idea.ai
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
name: Creative Fabrica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Creative Fabrica, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Creative Fabrica
provider_slug: creativefabrica
slug: creativefabrica-domain-security
source_filename: creativefabrica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.creativefabrica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:41:39 2027 GMT\n  hsts: null\n- host: www.idea.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:31:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.idea.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:31:17 2027 GMT\n  hsts: null\ndomains:\n- domain: creativefabrica.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: idea.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creativefabrica/security/creativefabrica-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Creative Marketplace
- Digital Assets
- Fonts
- Graphics
- Print on Demand
- Embroidery
- Design Tools
- Subscription Service
- Amsterdam
---
