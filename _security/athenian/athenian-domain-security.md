---
api_specs:
- filename: athenian-align-api-openapi.yml
  format: yaml
  label: Athenian Align API
  slug: athenian-align-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-align-api-openapi.yml
- filename: athenian-events-api-openapi.yml
  format: yaml
  label: Athenian Events API
  slug: athenian-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-events-api-openapi.yml
- filename: athenian-filter-api-openapi.yml
  format: yaml
  label: Athenian Filter API
  slug: athenian-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-filter-api-openapi.yml
- filename: athenian-get-api-openapi.yml
  format: yaml
  label: Athenian Get API
  slug: athenian-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-get-api-openapi.yml
- filename: athenian-histograms-api-openapi.yml
  format: yaml
  label: Athenian Histograms API
  slug: athenian-histograms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-histograms-api-openapi.yml
- filename: athenian-integrations-api-openapi.yml
  format: yaml
  label: Athenian Integrations API
  slug: athenian-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-integrations-api-openapi.yml
- filename: athenian-metrics-api-openapi.yml
  format: yaml
  label: Athenian Metrics API
  slug: athenian-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-metrics-api-openapi.yml
- filename: athenian-pagination-api-openapi.yml
  format: yaml
  label: Athenian Pagination API
  slug: athenian-pagination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-pagination-api-openapi.yml
- filename: athenian-registration-api-openapi.yml
  format: yaml
  label: Athenian Registration API
  slug: athenian-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-registration-api-openapi.yml
- filename: athenian-reposet-api-openapi.yml
  format: yaml
  label: Athenian Reposet API
  slug: athenian-reposet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-reposet-api-openapi.yml
- filename: athenian-security-api-openapi.yml
  format: yaml
  label: Athenian Security API
  slug: athenian-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-security-api-openapi.yml
- filename: athenian-settings-api-openapi.yml
  format: yaml
  label: Athenian Settings API
  slug: athenian-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-settings-api-openapi.yml
- filename: athenian-team-api-openapi.yml
  format: yaml
  label: Athenian Team API
  slug: athenian-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-team-api-openapi.yml
- filename: athenian-user-api-openapi.yml
  format: yaml
  label: Athenian User API
  slug: athenian-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-user-api-openapi.yml
- filename: athenian-version-api-openapi.yml
  format: yaml
  label: Athenian Version API
  slug: athenian-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenian/openapi/athenian-version-api-openapi.yml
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
  domain: athenian.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 contactemail "admin@athenian.co"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: athenian.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 22 09:01:38 2027 GMT
  host: athenian.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.athenian.co
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Athenian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Athenian, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Athenian
provider_slug: athenian
slug: athenian-domain-security
source_filename: athenian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: athenian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 09:01:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.athenian.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: athenian.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: athenian.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"admin@athenian.co\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/athenian/security/athenian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Engineering Intelligence
- Software Development Analytics
- Developer Productivity
- DevOps
- Metrics
- Version Control
- Jira
- CI/CD
- Analytics
---
