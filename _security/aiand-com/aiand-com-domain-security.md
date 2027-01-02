---
api_specs:
- filename: aiand-com-files-api-openapi.yml
  format: yaml
  label: ai& Files API
  slug: aiand-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-files-api-openapi.yml
- filename: aiand-com-logs-api-openapi.yml
  format: yaml
  label: ai& Logs API
  slug: aiand-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-logs-api-openapi.yml
- filename: aiand-com-openai-api-openapi.yml
  format: yaml
  label: ai& Openai API
  slug: aiand-com-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-openai-api-openapi.yml
- filename: aiand-com-uploads-api-openapi.yml
  format: yaml
  label: ai& Uploads API
  slug: aiand-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-uploads-api-openapi.yml
- filename: aiand-com-videos-api-openapi.yml
  format: yaml
  label: ai& Videos API
  slug: aiand-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aiand.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 10:54:50 2027 GMT
  host: www.aiand.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:49:34 2027 GMT
  host: docs.aiand.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 10:54:50 2027 GMT
  host: api.aiand.com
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
name: ai& Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ai&, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ai&
provider_slug: aiand-com
slug: aiand-com-domain-security
source_filename: aiand-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aiand.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:54:50 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.aiand.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:49:34 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.aiand.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:54:50 2027 GMT\n  hsts: null\ndomains:\n- domain: aiand.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiand-com/security/aiand-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Japan
- Inference
- Machine Learning
- Startups
---
