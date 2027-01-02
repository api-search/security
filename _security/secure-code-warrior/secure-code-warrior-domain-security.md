---
api_specs:
- filename: secure-code-warrior-assessments-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Assessments API
  slug: secure-code-warrior-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-assessments-api-openapi.yml
- filename: secure-code-warrior-audit-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Audit API
  slug: secure-code-warrior-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-audit-api-openapi.yml
- filename: secure-code-warrior-courses-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Courses API
  slug: secure-code-warrior-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-courses-api-openapi.yml
- filename: secure-code-warrior-learning-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Learning API
  slug: secure-code-warrior-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-learning-api-openapi.yml
- filename: secure-code-warrior-metrics-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Metrics API
  slug: secure-code-warrior-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-metrics-api-openapi.yml
- filename: secure-code-warrior-programs-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Programs API
  slug: secure-code-warrior-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-programs-api-openapi.yml
- filename: secure-code-warrior-teams-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Teams API
  slug: secure-code-warrior-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-teams-api-openapi.yml
- filename: secure-code-warrior-tournaments-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Tournaments API
  slug: secure-code-warrior-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-tournaments-api-openapi.yml
- filename: secure-code-warrior-training-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Training API
  slug: secure-code-warrior-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-training-api-openapi.yml
- filename: secure-code-warrior-users-api-openapi.yml
  format: yaml
  label: Secure Code Warrior Users API
  slug: secure-code-warrior-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-code-warrior/openapi/secure-code-warrior-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: securecodewarrior.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 21:22:38 2027 GMT
  host: www.securecodewarrior.com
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
- cert_expires: Mar 13 23:40:17 2027 GMT
  host: help.securecodewarrior.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: portal-api.securecodewarrior.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Secure Code Warrior Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Secure Code Warrior, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Secure Code Warrior
provider_slug: secure-code-warrior
slug: secure-code-warrior-domain-security
source_filename: secure-code-warrior-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.securecodewarrior.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:22:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.securecodewarrior.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:40:17 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: portal-api.securecodewarrior.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: securecodewarrior.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secure-code-warrior/security/secure-code-warrior-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Application Security
- Developer Training
- Security Education
- AppSec
- Secure Coding
- DevSecOps
---
