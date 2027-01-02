---
api_specs:
- filename: overops-alerts-api-openapi.yml
  format: yaml
  label: Overops Alerts API
  slug: overops-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-alerts-api-openapi.yml
- filename: overops-categories-api-openapi.yml
  format: yaml
  label: Overops Categories API
  slug: overops-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-categories-api-openapi.yml
- filename: overops-code-redaction-api-openapi.yml
  format: yaml
  label: Overops Code Redaction API
  slug: overops-code-redaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-code-redaction-api-openapi.yml
- filename: overops-data-redaction-api-openapi.yml
  format: yaml
  label: Overops Data Redaction API
  slug: overops-data-redaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-data-redaction-api-openapi.yml
- filename: overops-entry-points-api-openapi.yml
  format: yaml
  label: Overops Entry Points API
  slug: overops-entry-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-entry-points-api-openapi.yml
- filename: overops-environment-management-api-openapi.yml
  format: yaml
  label: Overops Environment Management API
  slug: overops-environment-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-environment-management-api-openapi.yml
- filename: overops-events-api-openapi.yml
  format: yaml
  label: Overops Events API
  slug: overops-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-events-api-openapi.yml
- filename: overops-general-api-openapi.yml
  format: yaml
  label: Overops General API
  slug: overops-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-general-api-openapi.yml
- filename: overops-labels-api-openapi.yml
  format: yaml
  label: Overops Labels API
  slug: overops-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-labels-api-openapi.yml
- filename: overops-publish-metrics-api-openapi.yml
  format: yaml
  label: Overops Publish Metrics API
  slug: overops-publish-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-publish-metrics-api-openapi.yml
- filename: overops-system-metrics-api-openapi.yml
  format: yaml
  label: Overops System Metrics API
  slug: overops-system-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-system-metrics-api-openapi.yml
- filename: overops-team-management-api-openapi.yml
  format: yaml
  label: Overops Team Management API
  slug: overops-team-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-team-management-api-openapi.yml
- filename: overops-timers-api-openapi.yml
  format: yaml
  label: Overops Timers API
  slug: overops-timers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-timers-api-openapi.yml
- filename: overops-udfs-api-openapi.yml
  format: yaml
  label: Overops UDFs API
  slug: overops-udfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-udfs-api-openapi.yml
- filename: overops-view-metrics-api-openapi.yml
  format: yaml
  label: Overops View Metrics API
  slug: overops-view-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-view-metrics-api-openapi.yml
- filename: overops-views-api-openapi.yml
  format: yaml
  label: Overops Views API
  slug: overops-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overops/openapi/overops-views-api-openapi.yml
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
  domain: overops.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 20:36:38 2027 GMT
  host: overops.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 05:42:48 2027 GMT
  host: doc.overops.com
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
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: api.overops.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Overops Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Overops, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Overops
provider_slug: overops
slug: overops-domain-security
source_filename: overops-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: overops.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:36:38 2027 GMT\n  hsts: false\n- host: doc.overops.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:42:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.overops.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: overops.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overops/security/overops-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Observability
- Reliability
- Error Monitoring
- Application Performance
- Java
- DevOps
- Code Quality
---
