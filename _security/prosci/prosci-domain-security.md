---
api_specs:
- filename: prosci-adkar-assessments-api-openapi.yml
  format: yaml
  label: Prosci ADKAR Assessments API
  slug: prosci-adkar-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-adkar-assessments-api-openapi.yml
- filename: prosci-change-plans-api-openapi.yml
  format: yaml
  label: Prosci Change Plans API
  slug: prosci-change-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-change-plans-api-openapi.yml
- filename: prosci-organizations-api-openapi.yml
  format: yaml
  label: Prosci Organizations API
  slug: prosci-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-organizations-api-openapi.yml
- filename: prosci-pct-assessments-api-openapi.yml
  format: yaml
  label: Prosci PCT Assessments API
  slug: prosci-pct-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-pct-assessments-api-openapi.yml
- filename: prosci-projects-api-openapi.yml
  format: yaml
  label: Prosci Projects API
  slug: prosci-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-projects-api-openapi.yml
- filename: prosci-risk-assessment-api-openapi.yml
  format: yaml
  label: Prosci Risk Assessment API
  slug: prosci-risk-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-risk-assessment-api-openapi.yml
- filename: prosci-stakeholders-api-openapi.yml
  format: yaml
  label: Prosci Stakeholders API
  slug: prosci-stakeholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-stakeholders-api-openapi.yml
- filename: prosci-training-api-openapi.yml
  format: yaml
  label: Prosci Training API
  slug: prosci-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosci/openapi/prosci-training-api-openapi.yml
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
  domain: prosci.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Feb 18 11:47:25 2027 GMT
  host: www.prosci.com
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
- host: api.prosci.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Prosci Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prosci, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Prosci
provider_slug: prosci
slug: prosci-domain-security
source_filename: prosci-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prosci.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:47:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.prosci.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: prosci.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prosci/security/prosci-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Change Management
- Methodology
- Training
---
