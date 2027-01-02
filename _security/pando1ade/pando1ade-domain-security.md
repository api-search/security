---
api_specs:
- filename: pando1ade-authentication-api-openapi.yml
  format: yaml
  label: Pando Authentication API
  slug: pando1ade-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-authentication-api-openapi.yml
- filename: pando1ade-inbound-apis-api-openapi.yml
  format: yaml
  label: Pando Inbound APIs API
  slug: pando1ade-inbound-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-inbound-apis-api-openapi.yml
- filename: pando1ade-outbound-apis-api-openapi.yml
  format: yaml
  label: Pando Outbound APIs API
  slug: pando1ade-outbound-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-outbound-apis-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:itsupport@pando.ai"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pando.ai
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 06:55:28 2027 GMT
  host: pando.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pando Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pando, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pando
provider_slug: pando1ade
slug: pando1ade-domain-security
source_filename: pando1ade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pando.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:55:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pando.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:itsupport@pando.ai\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pando1ade/security/pando1ade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transportation
- Artificial Intelligence
- Logistics
- Enterprise
- TMS
---
