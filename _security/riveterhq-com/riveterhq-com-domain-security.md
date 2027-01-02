---
api_specs:
- filename: riveterhq-com-account-api-openapi.yml
  format: yaml
  label: riveterhq-com Account API
  slug: riveterhq-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-account-api-openapi.yml
- filename: riveterhq-com-configured-list-builds-api-openapi.yml
  format: yaml
  label: riveterhq-com Configured list builds API
  slug: riveterhq-com-configured-list-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-configured-list-builds-api-openapi.yml
- filename: riveterhq-com-datasets-api-openapi.yml
  format: yaml
  label: riveterhq-com Datasets API
  slug: riveterhq-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-datasets-api-openapi.yml
- filename: riveterhq-com-enrich-api-openapi.yml
  format: yaml
  label: riveterhq-com Enrich API
  slug: riveterhq-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-enrich-api-openapi.yml
- filename: riveterhq-com-extractions-api-openapi.yml
  format: yaml
  label: riveterhq-com Extractions API
  slug: riveterhq-com-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-extractions-api-openapi.yml
- filename: riveterhq-com-monitors-api-openapi.yml
  format: yaml
  label: riveterhq-com Monitors API
  slug: riveterhq-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-monitors-api-openapi.yml
- filename: riveterhq-com-runs-api-openapi.yml
  format: yaml
  label: riveterhq-com Runs API
  slug: riveterhq-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-runs-api-openapi.yml
- filename: riveterhq-com-tools-api-openapi.yml
  format: yaml
  label: riveterhq-com Tools API
  slug: riveterhq-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riveterhq-com/openapi/riveterhq-com-tools-api-openapi.yml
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
  domain: riveterhq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 17:15:59 2027 GMT
  host: riveterhq.com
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
- cert_expires: Mar  9 02:14:35 2027 GMT
  host: docs.riveterhq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 15:20:06 2027 GMT
  host: api.riveterhq.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: riveterhq-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for riveterhq-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: riveterhq-com
provider_slug: riveterhq-com
slug: riveterhq-com-domain-security
source_filename: riveterhq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: riveterhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:15:59 2027 GMT\n  hsts: false\n- host: docs.riveterhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 02:14:35 2027 GMT\n  hsts: false\n- host: api.riveterhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:20:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: riveterhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/riveterhq-com/security/riveterhq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Web Data
- Extraction
- Data Enrichment
- Automation
---
