---
api_specs:
- filename: manifest-cyber-assets-api-openapi.yml
  format: yaml
  label: Manifest Cyber Assets API
  slug: manifest-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifest-cyber/openapi/manifest-cyber-assets-api-openapi.yml
- filename: manifest-cyber-organizations-api-openapi.yml
  format: yaml
  label: Manifest Cyber Organizations API
  slug: manifest-cyber-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifest-cyber/openapi/manifest-cyber-organizations-api-openapi.yml
- filename: manifest-cyber-products-api-openapi.yml
  format: yaml
  label: Manifest Cyber Products API
  slug: manifest-cyber-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifest-cyber/openapi/manifest-cyber-products-api-openapi.yml
- filename: manifest-cyber-sboms-api-openapi.yml
  format: yaml
  label: Manifest Cyber SBO Ms API
  slug: manifest-cyber-sboms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifest-cyber/openapi/manifest-cyber-sboms-api-openapi.yml
- filename: manifest-cyber-users-api-openapi.yml
  format: yaml
  label: Manifest Cyber Users API
  slug: manifest-cyber-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifest-cyber/openapi/manifest-cyber-users-api-openapi.yml
- filename: manifest-cyber-vulnerabilities-api-openapi.yml
  format: yaml
  label: Manifest Cyber Vulnerabilities API
  slug: manifest-cyber-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifest-cyber/openapi/manifest-cyber-vulnerabilities-api-openapi.yml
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
  domain: manifestcyber.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
  - slack
hosts:
- cert_expires: Feb 13 14:47:10 2027 GMT
  host: manifestcyber.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 17:02:31 2027 GMT
  host: api-docs.manifestcyber.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 05:17:12 2027 GMT
  host: app.manifestcyber.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Manifest Cyber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manifest Cyber, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Manifest Cyber
provider_slug: manifest-cyber
slug: manifest-cyber-domain-security
source_filename: manifest-cyber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manifestcyber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:47:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.manifestcyber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:02:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.manifestcyber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 05:17:12 2027 GMT\n  hsts: false\ndomains:\n- domain: manifestcyber.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/manifest-cyber/security/manifest-cyber-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cybersecurity
- SBOM
- Supply Chain Security
- Vulnerability Management
---
