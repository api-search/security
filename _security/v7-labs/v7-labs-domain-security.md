---
api_specs:
- filename: v7-labs-annotations-api-openapi.yml
  format: yaml
  label: V7 Annotations API
  slug: v7-labs-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v7-labs/openapi/v7-labs-annotations-api-openapi.yml
- filename: v7-labs-classes-api-openapi.yml
  format: yaml
  label: V7 Classes API
  slug: v7-labs-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v7-labs/openapi/v7-labs-classes-api-openapi.yml
- filename: v7-labs-datasets-api-openapi.yml
  format: yaml
  label: V7 Datasets API
  slug: v7-labs-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v7-labs/openapi/v7-labs-datasets-api-openapi.yml
- filename: v7-labs-exports-api-openapi.yml
  format: yaml
  label: V7 Exports API
  slug: v7-labs-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v7-labs/openapi/v7-labs-exports-api-openapi.yml
- filename: v7-labs-items-api-openapi.yml
  format: yaml
  label: V7 Items API
  slug: v7-labs-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v7-labs/openapi/v7-labs-items-api-openapi.yml
- filename: v7-labs-workflows-api-openapi.yml
  format: yaml
  label: V7 Workflows API
  slug: v7-labs-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v7-labs/openapi/v7-labs-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: v7labs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 15:01:59 2027 GMT
  host: www.v7labs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 09:41:57 2027 GMT
  host: docs.v7labs.com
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
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: darwin.v7labs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: V7 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for V7, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: V7
provider_slug: v7-labs
slug: v7-labs-domain-security
source_filename: v7-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.v7labs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:01:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.v7labs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 09:41:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: darwin.v7labs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: v7labs.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/v7-labs/security/v7-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Training Data
- Data Labeling
- Annotation
- Document AI
- Computer Vision
---
