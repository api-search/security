---
api_specs:
- filename: strand-ai-jobs-api-openapi.yml
  format: yaml
  label: Strand AI Jobs API
  slug: strand-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strand-ai/openapi/strand-ai-jobs-api-openapi.yml
- filename: strand-ai-predict-api-openapi.yml
  format: yaml
  label: Strand AI Predict API
  slug: strand-ai-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strand-ai/openapi/strand-ai-predict-api-openapi.yml
- filename: strand-ai-samples-api-openapi.yml
  format: yaml
  label: Strand AI Samples API
  slug: strand-ai-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strand-ai/openapi/strand-ai-samples-api-openapi.yml
- filename: strand-ai-uploads-api-openapi.yml
  format: yaml
  label: Strand AI Uploads API
  slug: strand-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strand-ai/openapi/strand-ai-uploads-api-openapi.yml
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
  domain: strandai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 20 09:45:18 2027 GMT
  host: strandai.com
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
- cert_expires: Feb 12 05:49:21 2027 GMT
  host: docs.strandai.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun  5 22:16:35 2027 GMT
  host: app.strandai.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Strand AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strand AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Strand AI
provider_slug: strand-ai
slug: strand-ai-domain-security
source_filename: strand-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strandai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 09:45:18 2027 GMT\n  hsts: false\n- host: docs.strandai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:49:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.strandai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 22:16:35 2027 GMT\n  hsts: false\ndomains:\n- domain: strandai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strand-ai/security/strand-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Life Sciences
- Spatial Biology
- Bioinformatics
- Drug Discovery
- Foundation Models
- Digital Pathology
- Healthcare
---
