---
api_specs:
- filename: machinemetrics-machinemetrics-api-api-openapi.yml
  format: yaml
  label: MachineMetrics MachineMetrics API
  slug: machinemetrics-machinemetrics-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinemetrics/openapi/machinemetrics-machinemetrics-api-api-openapi.yml
- filename: machinemetrics-mmdevcli-api-openapi.yml
  format: yaml
  label: MachineMetrics Mmdevcli API
  slug: machinemetrics-mmdevcli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinemetrics/openapi/machinemetrics-mmdevcli-api-openapi.yml
- filename: machinemetrics-ping-api-openapi.yml
  format: yaml
  label: MachineMetrics Ping API
  slug: machinemetrics-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinemetrics/openapi/machinemetrics-ping-api-openapi.yml
- filename: machinemetrics-reports-api-openapi.yml
  format: yaml
  label: MachineMetrics Reports API
  slug: machinemetrics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinemetrics/openapi/machinemetrics-reports-api-openapi.yml
- filename: machinemetrics-graph-ql-api-openapi.yml
  format: yaml
  label: MachineMetrics Graph QL API
  slug: machinemetrics-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinemetrics/openapi/machinemetrics-graph-ql-api-openapi.yml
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
  domain: machinemetrics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 14 00:32:39 2027 GMT
  host: www.machinemetrics.com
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
- cert_expires: Mar 13 09:30:41 2027 GMT
  host: developers.machinemetrics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  3 01:12:52 2027 GMT
  host: api.machinemetrics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MachineMetrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MachineMetrics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MachineMetrics
provider_slug: machinemetrics
slug: machinemetrics-domain-security
source_filename: machinemetrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.machinemetrics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:32:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.machinemetrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 09:30:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.machinemetrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 01:12:52 2027 GMT\n  hsts: null\ndomains:\n- domain: machinemetrics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/machinemetrics/security/machinemetrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Manufacturing
- Artificial Intelligence
- MES
- IoT
- Software-as-a-Service
---
