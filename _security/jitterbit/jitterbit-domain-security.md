---
api_specs:
- filename: jitterbit-login-api-openapi.yml
  format: yaml
  label: Jitterbit Login API
  slug: jitterbit-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jitterbit/openapi/jitterbit-login-api-openapi.yml
- filename: jitterbit-operations-api-openapi.yml
  format: yaml
  label: Jitterbit Operations API
  slug: jitterbit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jitterbit/openapi/jitterbit-operations-api-openapi.yml
- filename: jitterbit-projects-api-openapi.yml
  format: yaml
  label: Jitterbit Projects API
  slug: jitterbit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jitterbit/openapi/jitterbit-projects-api-openapi.yml
- filename: jitterbit-schedules-api-openapi.yml
  format: yaml
  label: Jitterbit Schedules API
  slug: jitterbit-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jitterbit/openapi/jitterbit-schedules-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:operations@jitterbit.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jitterbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: www.jitterbit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 13:19:18 2027 GMT
  host: developer.jitterbit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 03:33:47 2027 GMT
  host: docs.jitterbit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jitterbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jitterbit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Jitterbit
provider_slug: jitterbit
slug: jitterbit-domain-security
source_filename: jitterbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jitterbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.jitterbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 13:19:18 2027 GMT\n  hsts: false\n- host: docs.jitterbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:33:47 2027 GMT\n  hsts: false\ndomains:\n- domain: jitterbit.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:operations@jitterbit.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jitterbit/security/jitterbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- API Management
- Automation
- Integration
- iPaaS
- EDI
- Low-Code
- Enterprise
- API Gateway
- Workflow Automation
- Connectors
---
