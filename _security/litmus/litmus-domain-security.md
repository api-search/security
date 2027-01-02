---
api_specs:
- filename: litmus-analytics-api-openapi.yml
  format: yaml
  label: Litmus Analytics API
  slug: litmus-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-analytics-api-openapi.yml
- filename: litmus-campaigns-api-openapi.yml
  format: yaml
  label: Litmus Campaigns API
  slug: litmus-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-campaigns-api-openapi.yml
- filename: litmus-clients-api-openapi.yml
  format: yaml
  label: Litmus Clients API
  slug: litmus-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-clients-api-openapi.yml
- filename: litmus-previews-api-openapi.yml
  format: yaml
  label: Litmus Previews API
  slug: litmus-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-previews-api-openapi.yml
- filename: litmus-results-api-openapi.yml
  format: yaml
  label: Litmus Results API
  slug: litmus-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-results-api-openapi.yml
- filename: litmus-tests-api-openapi.yml
  format: yaml
  label: Litmus Tests API
  slug: litmus-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-tests-api-openapi.yml
- filename: litmus-ftpsites-api-openapi.yml
  format: yaml
  label: Litmus Ftp Sites API
  slug: litmus-ftpsites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus/openapi/litmus-ftpsites-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: litmus.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - docusign
  - microsoft
hosts:
- cert_expires: Jan 29 08:13:02 2027 GMT
  host: www.litmus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 10:02:45 2027 GMT
  host: docs.litmus.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: analytics-api.litmus.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Litmus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Litmus, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Litmus
provider_slug: litmus
slug: litmus-domain-security
source_filename: litmus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.litmus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:13:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.litmus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:02:45 2027 GMT\n  hsts: false\n- host: analytics-api.litmus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: litmus.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/litmus/security/litmus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Developer Tools
- Email Testing
- Marketing Tools
- Quality Assurance
- Email
---
