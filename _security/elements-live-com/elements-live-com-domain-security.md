---
api_specs:
- filename: elements-live-com-elements-api-openapi.yml
  format: yaml
  label: Elements Live Elements API
  slug: elements-live-com-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elements-live-com/openapi/elements-live-com-elements-api-openapi.yml
- filename: elements-live-com-lab-api-openapi.yml
  format: yaml
  label: Elements Live Lab API
  slug: elements-live-com-lab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elements-live-com/openapi/elements-live-com-lab-api-openapi.yml
- filename: elements-live-com-research-api-openapi.yml
  format: yaml
  label: Elements Live Research API
  slug: elements-live-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elements-live-com/openapi/elements-live-com-research-api-openapi.yml
- filename: elements-live-com-subjects-api-openapi.yml
  format: yaml
  label: Elements Live Subjects API
  slug: elements-live-com-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elements-live-com/openapi/elements-live-com-subjects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elements-live.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 05:13:41 2027 GMT
  host: elements-live.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:59:59 2027 GMT
  host: www.elements-live.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elements Live Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elements Live, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Elements Live
provider_slug: elements-live-com
slug: elements-live-com-domain-security
source_filename: elements-live-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elements-live.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:13:41 2027 GMT\n  hsts: false\n- host: www.elements-live.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: elements-live.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elements-live-com/security/elements-live-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Research
- Science
- Metrics
- Dashboards
- Data
---
