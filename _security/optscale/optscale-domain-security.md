---
api_specs:
- filename: optscale-authentication-api-openapi.yml
  format: yaml
  label: OptScale Authentication API
  slug: optscale-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-authentication-api-openapi.yml
- filename: optscale-cloud-accounts-api-openapi.yml
  format: yaml
  label: OptScale Cloud Accounts API
  slug: optscale-cloud-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-cloud-accounts-api-openapi.yml
- filename: optscale-employees-api-openapi.yml
  format: yaml
  label: OptScale Employees API
  slug: optscale-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-employees-api-openapi.yml
- filename: optscale-expenses-api-openapi.yml
  format: yaml
  label: OptScale Expenses API
  slug: optscale-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-expenses-api-openapi.yml
- filename: optscale-optimizations-api-openapi.yml
  format: yaml
  label: OptScale Optimizations API
  slug: optscale-optimizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-optimizations-api-openapi.yml
- filename: optscale-organizations-api-openapi.yml
  format: yaml
  label: OptScale Organizations API
  slug: optscale-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-organizations-api-openapi.yml
- filename: optscale-pools-api-openapi.yml
  format: yaml
  label: OptScale Pools API
  slug: optscale-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-pools-api-openapi.yml
- filename: optscale-recommendations-api-openapi.yml
  format: yaml
  label: OptScale Recommendations API
  slug: optscale-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-recommendations-api-openapi.yml
- filename: optscale-resources-api-openapi.yml
  format: yaml
  label: OptScale Resources API
  slug: optscale-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optscale/openapi/optscale-resources-api-openapi.yml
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
  domain: hystax.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: optscale.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 21:57:21 2027 GMT
  host: hystax.com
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
- cert_expires: Feb  5 02:36:41 2027 GMT
  host: my.optscale.com
  hsts: true
  hsts_max_age: 31536000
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
name: OptScale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OptScale, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OptScale
provider_slug: optscale
slug: optscale-domain-security
source_filename: optscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hystax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:57:21 2027 GMT\n  hsts: false\n- host: my.optscale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:36:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hystax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: optscale.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optscale/security/optscale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- FinOps
- Cost Optimization
- Cloud
- Kubernetes
- Open Source
---
