---
api_specs:
- filename: smallstep-authentication-api-openapi.yml
  format: yaml
  label: SmallStep Authentication API
  slug: smallstep-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallstep/openapi/smallstep-authentication-api-openapi.yml
- filename: smallstep-certificates-api-openapi.yml
  format: yaml
  label: SmallStep Certificates API
  slug: smallstep-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallstep/openapi/smallstep-certificates-api-openapi.yml
- filename: smallstep-credentials-api-openapi.yml
  format: yaml
  label: SmallStep Credentials API
  slug: smallstep-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallstep/openapi/smallstep-credentials-api-openapi.yml
- filename: smallstep-device-inventory-api-openapi.yml
  format: yaml
  label: SmallStep Device Inventory API
  slug: smallstep-device-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallstep/openapi/smallstep-device-inventory-api-openapi.yml
- filename: smallstep-pki-architecture-api-openapi.yml
  format: yaml
  label: SmallStep PKI Architecture API
  slug: smallstep-pki-architecture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallstep/openapi/smallstep-pki-architecture-api-openapi.yml
- filename: smallstep-protect-api-openapi.yml
  format: yaml
  label: SmallStep Protect API
  slug: smallstep-protect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallstep/openapi/smallstep-protect-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smallstep.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
hosts:
- cert_expires: Jan 29 16:12:00 2027 GMT
  host: www.smallstep.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:12:00 2027 GMT
  host: smallstep.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:45:33 2027 GMT
  host: gateway.smallstep.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SmallStep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmallStep, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SmallStep
provider_slug: smallstep
slug: smallstep-domain-security
source_filename: smallstep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smallstep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:12:00 2027 GMT\n  hsts: false\n- host: smallstep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:12:00 2027 GMT\n  hsts: false\n- host: gateway.smallstep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:45:33 2027 GMT\n  hsts: false\ndomains:\n- domain: smallstep.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smallstep/security/smallstep-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Developer Tools
- Certificate Authority
- PKI
- Device Identity
- Zero Trust
- Certificate Management
- mTLS
- ACME
- SSH
- Security
---
