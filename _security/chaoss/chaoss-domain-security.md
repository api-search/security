---
api_specs:
- filename: chaoss-complexity-api-openapi.yml
  format: yaml
  label: CHAOSS Complexity API
  slug: chaoss-complexity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-complexity-api-openapi.yml
- filename: chaoss-dei-badging-api-openapi.yml
  format: yaml
  label: CHAOSS DEI Badging API
  slug: chaoss-dei-badging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-dei-badging-api-openapi.yml
- filename: chaoss-evolution-api-openapi.yml
  format: yaml
  label: CHAOSS Evolution API
  slug: chaoss-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-evolution-api-openapi.yml
- filename: chaoss-experimental-api-openapi.yml
  format: yaml
  label: CHAOSS Experimental API
  slug: chaoss-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-experimental-api-openapi.yml
- filename: chaoss-login-api-openapi.yml
  format: yaml
  label: CHAOSS Login API
  slug: chaoss-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-login-api-openapi.yml
- filename: chaoss-risk-api-openapi.yml
  format: yaml
  label: CHAOSS Risk API
  slug: chaoss-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-risk-api-openapi.yml
- filename: chaoss-utility-api-openapi.yml
  format: yaml
  label: CHAOSS Utility API
  slug: chaoss-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-utility-api-openapi.yml
- filename: chaoss-value-api-openapi.yml
  format: yaml
  label: CHAOSS Value API
  slug: chaoss-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-value-api-openapi.yml
- filename: chaoss-visualizations-api-openapi.yml
  format: yaml
  label: CHAOSS Visualizations API
  slug: chaoss-visualizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaoss/openapi/chaoss-visualizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chaoss.community
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: collectoss.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 18:00:37 2027 GMT
  host: chaoss.community
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 15:03:38 2027 GMT
  host: www.chaoss.community
  hsts: false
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
- cert_expires: Feb 17 11:32:48 2027 GMT
  host: docs.collectoss.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CHAOSS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CHAOSS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CHAOSS
provider_slug: chaoss
slug: chaoss-domain-security
source_filename: chaoss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chaoss.community\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:00:37 2027 GMT\n  hsts: false\n- host: www.chaoss.community\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:03:38 2027 GMT\n  hsts: false\n- host: docs.collectoss.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:32:48 2027 GMT\n  hsts: null\ndomains:\n- domain: chaoss.community\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: collectoss.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chaoss/security/chaoss-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Analytics
- Community Health
- DEI
- Linux Foundation
- Metrics
- Observability
- Open Source
- Risk Management
- Sustainability
---
