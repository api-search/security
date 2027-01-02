---
api_specs:
- filename: galatea-bio-auth-api-openapi.yml
  format: yaml
  label: Galatea Bio Auth API
  slug: galatea-bio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-auth-api-openapi.yml
- filename: galatea-bio-credit-api-openapi.yml
  format: yaml
  label: Galatea Bio Credit API
  slug: galatea-bio-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-credit-api-openapi.yml
- filename: galatea-bio-dashboard-api-openapi.yml
  format: yaml
  label: Galatea Bio Dashboard API
  slug: galatea-bio-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-dashboard-api-openapi.yml
- filename: galatea-bio-data-api-openapi.yml
  format: yaml
  label: Galatea Bio Data API
  slug: galatea-bio-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-data-api-openapi.yml
- filename: galatea-bio-exec-api-openapi.yml
  format: yaml
  label: Galatea Bio Exec API
  slug: galatea-bio-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-exec-api-openapi.yml
- filename: galatea-bio-internal-api-openapi.yml
  format: yaml
  label: Galatea Bio Internal API
  slug: galatea-bio-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-internal-api-openapi.yml
- filename: galatea-bio-notification-api-openapi.yml
  format: yaml
  label: Galatea Bio Notification API
  slug: galatea-bio-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-notification-api-openapi.yml
- filename: galatea-bio-organizations-api-openapi.yml
  format: yaml
  label: Galatea Bio Organizations API
  slug: galatea-bio-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-organizations-api-openapi.yml
- filename: galatea-bio-statistics-api-openapi.yml
  format: yaml
  label: Galatea Bio Statistics API
  slug: galatea-bio-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-statistics-api-openapi.yml
- filename: galatea-bio-users-api-openapi.yml
  format: yaml
  label: Galatea Bio Users API
  slug: galatea-bio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galatea-bio/openapi/galatea-bio-users-api-openapi.yml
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
  domain: galatea.bio
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 14:52:20 2027 GMT
  host: galatea.bio
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 13:00:05 2027 GMT
  host: docs.galatea.bio
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 21:40:36 2027 GMT
  host: api.galatea.bio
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
name: Galatea Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Galatea Bio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Galatea Bio
provider_slug: galatea-bio
slug: galatea-bio-domain-security
source_filename: galatea-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: galatea.bio\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:52:20 2027 GMT\n  hsts: false\n- host: docs.galatea.bio\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 13:00:05 2027 GMT\n  hsts: false\n- host: api.galatea.bio\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:40:36 2027 GMT\n  hsts: null\ndomains:\n- domain: galatea.bio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/galatea-bio/security/galatea-bio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Genomics
- Bioinformatics
- Ancestry
- Precision Medicine
- Polygenic Risk Score
- Clinical Laboratory
- Genetic Testing
- Biobank
- Life Sciences
- Health
- Sequencing
---
