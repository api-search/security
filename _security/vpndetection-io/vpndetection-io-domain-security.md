---
api_specs:
- filename: vpndetection-io-account-api-openapi.yml
  format: yaml
  label: VPNDetection Account API
  slug: vpndetection-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-account-api-openapi.yml
- filename: vpndetection-io-api-keys-api-openapi.yml
  format: yaml
  label: VPNDetection API keys API
  slug: vpndetection-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-api-keys-api-openapi.yml
- filename: vpndetection-io-authorization-api-openapi.yml
  format: yaml
  label: VPNDetection Authorization API
  slug: vpndetection-io-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-authorization-api-openapi.yml
- filename: vpndetection-io-database-api-openapi.yml
  format: yaml
  label: VPNDetection Database API
  slug: vpndetection-io-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-database-api-openapi.yml
- filename: vpndetection-io-entitlement-api-openapi.yml
  format: yaml
  label: VPNDetection Entitlement API
  slug: vpndetection-io-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-entitlement-api-openapi.yml
- filename: vpndetection-io-lookup-api-openapi.yml
  format: yaml
  label: VPNDetection Lookup API
  slug: vpndetection-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-lookup-api-openapi.yml
- filename: vpndetection-io-organization-api-openapi.yml
  format: yaml
  label: VPNDetection Organization API
  slug: vpndetection-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-organization-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vpndetection.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 03:13:41 2027 GMT
  host: vpndetection.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:13:41 2027 GMT
  host: docs.vpndetection.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:13:41 2027 GMT
  host: api.vpndetection.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VPNDetection Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VPNDetection, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VPNDetection
provider_slug: vpndetection-io
slug: vpndetection-io-domain-security
source_filename: vpndetection-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vpndetection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vpndetection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vpndetection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:13:41 2027 GMT\n  hsts: null\ndomains:\n- domain: vpndetection.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vpndetection-io/security/vpndetection-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- VPN
- IP
- Security
- Data
- Detection
---
