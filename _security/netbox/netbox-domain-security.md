---
api_specs:
- filename: netbox-authentication-check-api-openapi.yml
  format: yaml
  label: NetBox Authentication Check API
  slug: netbox-authentication-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-authentication-check-api-openapi.yml
- filename: netbox-circuits-api-openapi.yml
  format: yaml
  label: NetBox Circuits API
  slug: netbox-circuits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-circuits-api-openapi.yml
- filename: netbox-core-api-openapi.yml
  format: yaml
  label: NetBox Core API
  slug: netbox-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-core-api-openapi.yml
- filename: netbox-dcim-api-openapi.yml
  format: yaml
  label: NetBox Dcim API
  slug: netbox-dcim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-dcim-api-openapi.yml
- filename: netbox-extras-api-openapi.yml
  format: yaml
  label: NetBox Extras API
  slug: netbox-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-extras-api-openapi.yml
- filename: netbox-ipam-api-openapi.yml
  format: yaml
  label: NetBox Ipam API
  slug: netbox-ipam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-ipam-api-openapi.yml
- filename: netbox-schema-api-openapi.yml
  format: yaml
  label: NetBox Schema API
  slug: netbox-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-schema-api-openapi.yml
- filename: netbox-status-api-openapi.yml
  format: yaml
  label: NetBox Status API
  slug: netbox-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-status-api-openapi.yml
- filename: netbox-tenancy-api-openapi.yml
  format: yaml
  label: NetBox Tenancy API
  slug: netbox-tenancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-tenancy-api-openapi.yml
- filename: netbox-users-api-openapi.yml
  format: yaml
  label: NetBox Users API
  slug: netbox-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-users-api-openapi.yml
- filename: netbox-virtualization-api-openapi.yml
  format: yaml
  label: NetBox Virtualization API
  slug: netbox-virtualization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-virtualization-api-openapi.yml
- filename: netbox-vpn-api-openapi.yml
  format: yaml
  label: NetBox Vpn API
  slug: netbox-vpn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-vpn-api-openapi.yml
- filename: netbox-wireless-api-openapi.yml
  format: yaml
  label: NetBox Wireless API
  slug: netbox-wireless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox/openapi/netbox-wireless-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: netbox.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 19:51:59 2027 GMT
  host: netbox.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 13:21:50 2027 GMT
  host: docs.netbox.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:46:33 2027 GMT
  host: demo.netbox.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NetBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetBox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: NetBox
provider_slug: netbox
slug: netbox-domain-security
source_filename: netbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netbox.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:51:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.netbox.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 13:21:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: demo.netbox.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:46:33 2027 GMT\n  hsts: false\ndomains:\n- domain: netbox.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netbox/security/netbox-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data Center
- DCIM
- Infrastructure as Code
- IPAM
- Network Automation
- Network Management
- Open Source
- Source of Truth
---
