---
api_specs:
- filename: deepchecks-application-versions-api-openapi.yml
  format: yaml
  label: Deepchecks Application Versions API
  slug: deepchecks-application-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepchecks/openapi/deepchecks-application-versions-api-openapi.yml
- filename: deepchecks-applications-api-openapi.yml
  format: yaml
  label: Deepchecks Applications API
  slug: deepchecks-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepchecks/openapi/deepchecks-applications-api-openapi.yml
- filename: deepchecks-interactions-api-openapi.yml
  format: yaml
  label: Deepchecks Interactions API
  slug: deepchecks-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepchecks/openapi/deepchecks-interactions-api-openapi.yml
- filename: deepchecks-properties-api-openapi.yml
  format: yaml
  label: Deepchecks Properties API
  slug: deepchecks-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepchecks/openapi/deepchecks-properties-api-openapi.yml
- filename: deepchecks-spans-api-openapi.yml
  format: yaml
  label: Deepchecks Spans API
  slug: deepchecks-spans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepchecks/openapi/deepchecks-spans-api-openapi.yml
- filename: deepchecks-system-api-openapi.yml
  format: yaml
  label: Deepchecks System API
  slug: deepchecks-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepchecks/openapi/deepchecks-system-api-openapi.yml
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
  domain: deepchecks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 15:31:41 2027 GMT
  host: www.deepchecks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 16:18:25 2027 GMT
  host: llmdocs.deepchecks.com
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
- host: app.llm.deepchecks.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deepchecks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deepchecks, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Deepchecks
provider_slug: deepchecks
slug: deepchecks-domain-security
source_filename: deepchecks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deepchecks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:31:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: llmdocs.deepchecks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:18:25 2027 GMT\n  hsts: null\n- host: app.llm.deepchecks.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: deepchecks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepchecks/security/deepchecks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Evaluation
- Testing
- Monitoring
---
