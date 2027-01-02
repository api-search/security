---
api_specs:
- filename: knowjudges-com-ai-abuse-cases-api-openapi.yml
  format: yaml
  label: KnowJudges Ai Abuse Cases API
  slug: knowjudges-com-ai-abuse-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-ai-abuse-cases-api-openapi.yml
- filename: knowjudges-com-changes-api-openapi.yml
  format: yaml
  label: KnowJudges Changes API
  slug: knowjudges-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-changes-api-openapi.yml
- filename: knowjudges-com-counts-api-openapi.yml
  format: yaml
  label: KnowJudges Counts API
  slug: knowjudges-com-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-counts-api-openapi.yml
- filename: knowjudges-com-courts-api-openapi.yml
  format: yaml
  label: KnowJudges Courts API
  slug: knowjudges-com-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-courts-api-openapi.yml
- filename: knowjudges-com-health-api-openapi.yml
  format: yaml
  label: KnowJudges Health API
  slug: knowjudges-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-health-api-openapi.yml
- filename: knowjudges-com-immigration-api-openapi.yml
  format: yaml
  label: KnowJudges Immigration API
  slug: knowjudges-com-immigration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-immigration-api-openapi.yml
- filename: knowjudges-com-judges-api-openapi.yml
  format: yaml
  label: KnowJudges Judges API
  slug: knowjudges-com-judges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-judges-api-openapi.yml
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
  domain: knowjudges.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 00:55:39 2027 GMT
  host: knowjudges.com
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
- cert_expires: Feb 22 00:04:31 2027 GMT
  host: api.knowjudges.com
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
name: KnowJudges Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KnowJudges, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: KnowJudges
provider_slug: knowjudges-com
slug: knowjudges-com-domain-security
source_filename: knowjudges-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: knowjudges.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:55:39 2027 GMT\n  hsts: false\n- host: api.knowjudges.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:04:31 2027 GMT\n  hsts: false\ndomains:\n- domain: knowjudges.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knowjudges-com/security/knowjudges-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Judicial
- Data
- Legal
- Directory
---
