---
api_specs:
- filename: uq-issues-api-openapi.yml
  format: yaml
  label: University of Queensland Issues API
  slug: uq-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uq/openapi/uq-issues-api-openapi.yml
- filename: uq-status-api-openapi.yml
  format: yaml
  label: University of Queensland Status API
  slug: uq-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uq/openapi/uq-status-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:certificates@uq.edu.au"
  - 0 issue "globalsign.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: uq.edu.au
  spf: true
hosts:
- host: www.uq.edu.au
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1127)'
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: idp-prod.uq.edu.au
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: espace.library.uq.edu.au
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Queensland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Queensland, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Queensland
provider_slug: uq
slug: uq-domain-security
source_filename: uq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uq.edu.au\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1127)'\n  hsts: null\n- host: idp-prod.uq.edu.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\n- host: espace.library.uq.edu.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: uq.edu.au\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:certificates@uq.edu.au\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uq/security/uq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- Australia
- Group of Eight
- Research
- Institutional Repository
- Identity Federation
- Status
- Library
- Research Computing
- Open Data
---
