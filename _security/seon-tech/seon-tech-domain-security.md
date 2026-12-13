---
api_specs:
- filename: seon-tech-aml-api-openapi.yml
  format: yaml
  label: SEON AML API
  slug: seon-tech-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-aml-api-openapi.yml
- filename: seon-tech-bin-api-openapi.yml
  format: yaml
  label: SEON BIN API
  slug: seon-tech-bin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-bin-api-openapi.yml
- filename: seon-tech-email-api-openapi.yml
  format: yaml
  label: SEON Email API
  slug: seon-tech-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-email-api-openapi.yml
- filename: seon-tech-fraud-api-openapi.yml
  format: yaml
  label: SEON Fraud API
  slug: seon-tech-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-fraud-api-openapi.yml
- filename: seon-tech-ip-api-openapi.yml
  format: yaml
  label: SEON IP API
  slug: seon-tech-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-ip-api-openapi.yml
- filename: seon-tech-phone-api-openapi.yml
  format: yaml
  label: SEON Phone API
  slug: seon-tech-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-phone-api-openapi.yml
- filename: seon-tech-labels-api-openapi.yml
  format: yaml
  label: SEON Labels API
  slug: seon-tech-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seon-tech/openapi/seon-tech-labels-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: seon.io
  spf: true
hosts:
- cert_expires: Feb 11 22:43:49 2027 GMT
  host: seon.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 11:48:06 2027 GMT
  host: docs.seon.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.seon.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SEON Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEON, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SEON
provider_slug: seon-tech
slug: seon-tech-domain-security
source_filename: seon-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seon.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:43:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.seon.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.seon.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: seon.io\n  dnssec: true\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seon-tech/security/seon-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AML Compliance
- Device Intelligence
- Digital Footprint
- Fraud Prevention
- Identity Verification
- Risk Scoring
---
