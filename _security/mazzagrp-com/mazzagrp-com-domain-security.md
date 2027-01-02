---
api_specs:
- filename: mazzagrp-com-agents-api-openapi.yml
  format: yaml
  label: Mazza AI Agents API
  slug: mazzagrp-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-agents-api-openapi.yml
- filename: mazzagrp-com-analysis-api-openapi.yml
  format: yaml
  label: Mazza AI Analysis API
  slug: mazzagrp-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-analysis-api-openapi.yml
- filename: mazzagrp-com-automation-api-openapi.yml
  format: yaml
  label: Mazza AI Automation API
  slug: mazzagrp-com-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-automation-api-openapi.yml
- filename: mazzagrp-com-business-api-openapi.yml
  format: yaml
  label: Mazza AI Business API
  slug: mazzagrp-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-business-api-openapi.yml
- filename: mazzagrp-com-conversational-api-openapi.yml
  format: yaml
  label: Mazza AI Conversational API
  slug: mazzagrp-com-conversational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-conversational-api-openapi.yml
- filename: mazzagrp-com-creative-api-openapi.yml
  format: yaml
  label: Mazza AI Creative API
  slug: mazzagrp-com-creative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-creative-api-openapi.yml
- filename: mazzagrp-com-data-api-openapi.yml
  format: yaml
  label: Mazza AI Data API
  slug: mazzagrp-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-data-api-openapi.yml
- filename: mazzagrp-com-design-api-openapi.yml
  format: yaml
  label: Mazza AI Design API
  slug: mazzagrp-com-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-design-api-openapi.yml
- filename: mazzagrp-com-developer-api-openapi.yml
  format: yaml
  label: Mazza AI Developer API
  slug: mazzagrp-com-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-developer-api-openapi.yml
- filename: mazzagrp-com-free-api-openapi.yml
  format: yaml
  label: Mazza AI Free API
  slug: mazzagrp-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-free-api-openapi.yml
- filename: mazzagrp-com-knowledge-api-openapi.yml
  format: yaml
  label: Mazza AI Knowledge API
  slug: mazzagrp-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-knowledge-api-openapi.yml
- filename: mazzagrp-com-strategy-api-openapi.yml
  format: yaml
  label: Mazza AI Strategy API
  slug: mazzagrp-com-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazzagrp-com/openapi/mazzagrp-com-strategy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: .
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mazzagrp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 00:24:12 2027 GMT
  host: mazzagrp.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mazza AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mazza AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Mazza AI
provider_slug: mazzagrp-com
slug: mazzagrp-com-domain-security
source_filename: mazzagrp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mazzagrp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:24:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: mazzagrp.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: .\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mazzagrp-com/security/mazzagrp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Automation
- Custom Solutions
- Enterprise
- Machine Learning
---
