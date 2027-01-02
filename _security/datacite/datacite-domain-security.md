---
api_specs:
- filename: datacite-activities-api-openapi.yml
  format: yaml
  label: DataCite Activities API
  slug: datacite-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-activities-api-openapi.yml
- filename: datacite-client-prefixes-api-openapi.yml
  format: yaml
  label: DataCite Client Prefixes API
  slug: datacite-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-client-prefixes-api-openapi.yml
- filename: datacite-clients-api-openapi.yml
  format: yaml
  label: DataCite Clients API
  slug: datacite-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-clients-api-openapi.yml
- filename: datacite-events-api-openapi.yml
  format: yaml
  label: DataCite Events API
  slug: datacite-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-events-api-openapi.yml
- filename: datacite-heartbeat-api-openapi.yml
  format: yaml
  label: DataCite Heartbeat API
  slug: datacite-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-heartbeat-api-openapi.yml
- filename: datacite-prefixes-api-openapi.yml
  format: yaml
  label: DataCite Prefixes API
  slug: datacite-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-prefixes-api-openapi.yml
- filename: datacite-provider-prefixes-api-openapi.yml
  format: yaml
  label: DataCite Provider Prefixes API
  slug: datacite-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-provider-prefixes-api-openapi.yml
- filename: datacite-providers-api-openapi.yml
  format: yaml
  label: DataCite Providers API
  slug: datacite-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-providers-api-openapi.yml
- filename: datacite-publishers-api-openapi.yml
  format: yaml
  label: DataCite Publishers API
  slug: datacite-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-publishers-api-openapi.yml
- filename: datacite-report-types-api-openapi.yml
  format: yaml
  label: DataCite Report Types API
  slug: datacite-report-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-report-types-api-openapi.yml
- filename: datacite-reports-api-openapi.yml
  format: yaml
  label: DataCite Reports API
  slug: datacite-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-reports-api-openapi.yml
- filename: datacite-repositories-api-openapi.yml
  format: yaml
  label: DataCite Repositories API
  slug: datacite-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-repositories-api-openapi.yml
- filename: datacite-status-api-openapi.yml
  format: yaml
  label: DataCite Status API
  slug: datacite-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-status-api-openapi.yml
- filename: datacite-dois-api-openapi.yml
  format: yaml
  label: DataCite Dois API
  slug: datacite-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacite/openapi/datacite-dois-api-openapi.yml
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
  domain: datacite.org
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
- cert_expires: Mar 12 22:00:25 2027 GMT
  host: datacite.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 21:28:25 2027 GMT
  host: support.datacite.org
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
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.datacite.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DataCite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataCite, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataCite
provider_slug: datacite
slug: datacite-domain-security
source_filename: datacite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datacite.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 22:00:25 2027 GMT\n  hsts: false\n- host: support.datacite.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:28:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.datacite.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: datacite.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datacite/security/datacite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DOI
- Persistent Identifiers
- Scholarly Metadata
- Research Data
- Open Science
- Linked Data
- DataCite
- OAI-PMH
---
