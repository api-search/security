---
api_specs:
- filename: aqua-security-authentication-api-openapi.yml
  format: yaml
  label: Aqua Security Authentication API
  slug: aqua-security-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-security/openapi/aqua-security-authentication-api-openapi.yml
- filename: aqua-security-containers-api-openapi.yml
  format: yaml
  label: Aqua Security Containers API
  slug: aqua-security-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-security/openapi/aqua-security-containers-api-openapi.yml
- filename: aqua-security-images-api-openapi.yml
  format: yaml
  label: Aqua Security Images API
  slug: aqua-security-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-security/openapi/aqua-security-images-api-openapi.yml
- filename: aqua-security-policies-api-openapi.yml
  format: yaml
  label: Aqua Security Policies API
  slug: aqua-security-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-security/openapi/aqua-security-policies-api-openapi.yml
- filename: aqua-security-registries-api-openapi.yml
  format: yaml
  label: Aqua Security Registries API
  slug: aqua-security-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-security/openapi/aqua-security-registries-api-openapi.yml
- filename: aqua-security-users-api-openapi.yml
  format: yaml
  label: Aqua Security Users API
  slug: aqua-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-security/openapi/aqua-security-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aquasec.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - microsoft
  - openai
  - slack
  - twilio
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trivy.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 18:31:40 2027 GMT
  host: www.aquasec.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 20:02:20 2027 GMT
  host: trivy.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aqua Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aqua Security, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aqua Security
provider_slug: aqua-security
slug: aqua-security-domain-security
source_filename: aqua-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aquasec.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:31:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: trivy.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:02:20 2027 GMT\n  hsts: false\ndomains:\n- domain: aquasec.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - microsoft\n  - openai\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n- domain: trivy.dev\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aqua-security/security/aqua-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud-Native
- Containers
- Kubernetes
- Runtime Protection
- Security
- Vulnerability Scanning
---
