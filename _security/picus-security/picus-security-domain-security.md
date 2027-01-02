---
api_specs:
- filename: picus-security-activity-logs-api-openapi.yml
  format: yaml
  label: Picus Security Activity Logs API
  slug: picus-security-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-activity-logs-api-openapi.yml
- filename: picus-security-agents-api-openapi.yml
  format: yaml
  label: Picus Security Agents API
  slug: picus-security-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-agents-api-openapi.yml
- filename: picus-security-authentication-api-openapi.yml
  format: yaml
  label: Picus Security Authentication API
  slug: picus-security-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-authentication-api-openapi.yml
- filename: picus-security-instances-api-openapi.yml
  format: yaml
  label: Picus Security Instances API
  slug: picus-security-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-instances-api-openapi.yml
- filename: picus-security-integrations-api-openapi.yml
  format: yaml
  label: Picus Security Integrations API
  slug: picus-security-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-integrations-api-openapi.yml
- filename: picus-security-mitigation-api-openapi.yml
  format: yaml
  label: Picus Security Mitigation API
  slug: picus-security-mitigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-mitigation-api-openapi.yml
- filename: picus-security-simulation-latest-result-api-openapi.yml
  format: yaml
  label: Picus Security Simulation Latest Result API
  slug: picus-security-simulation-latest-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulation-latest-result-api-openapi.yml
- filename: picus-security-simulation-result-api-openapi.yml
  format: yaml
  label: Picus Security Simulation Result API
  slug: picus-security-simulation-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulation-result-api-openapi.yml
- filename: picus-security-simulation-result-reports-api-openapi.yml
  format: yaml
  label: Picus Security Simulation Result Reports API
  slug: picus-security-simulation-result-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulation-result-reports-api-openapi.yml
- filename: picus-security-simulations-api-openapi.yml
  format: yaml
  label: Picus Security Simulations API
  slug: picus-security-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulations-api-openapi.yml
- filename: picus-security-summary-api-openapi.yml
  format: yaml
  label: Picus Security Summary API
  slug: picus-security-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-summary-api-openapi.yml
- filename: picus-security-templates-api-openapi.yml
  format: yaml
  label: Picus Security Templates API
  slug: picus-security-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-templates-api-openapi.yml
- filename: picus-security-threats-api-openapi.yml
  format: yaml
  label: Picus Security Threats API
  slug: picus-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-threats-api-openapi.yml
- filename: picus-security-users-api-openapi.yml
  format: yaml
  label: Picus Security Users API
  slug: picus-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: picussecurity.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Jan 26 17:07:23 2027 GMT
  host: www.picussecurity.com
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
- cert_expires: Jan 29 23:19:09 2027 GMT
  host: apidocs.picussecurity.com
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
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: api.picussecurity.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Picus Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Picus Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Picus Security
provider_slug: picus-security
slug: picus-security-domain-security
source_filename: picus-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.picussecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:07:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.picussecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:19:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.picussecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: picussecurity.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/picus-security/security/picus-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cybersecurity
- Security Validation
- Breach and Attack Simulation
- Adversarial Exposure Validation
- Continuous Threat Exposure Management
- Penetration Testing
- Threat Intelligence
- Mitre Attack
- Detection Engineering
- Security Operations
---
