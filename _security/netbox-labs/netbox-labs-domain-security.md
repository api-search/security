---
api_specs:
- filename: netbox-labs-authentication-check-api-openapi.yml
  format: yaml
  label: NetBox Labs Authentication Check API
  slug: netbox-labs-authentication-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-authentication-check-api-openapi.yml
- filename: netbox-labs-circuits-api-openapi.yml
  format: yaml
  label: NetBox Labs Circuits API
  slug: netbox-labs-circuits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-circuits-api-openapi.yml
- filename: netbox-labs-core-api-openapi.yml
  format: yaml
  label: NetBox Labs Core API
  slug: netbox-labs-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-core-api-openapi.yml
- filename: netbox-labs-dcim-api-openapi.yml
  format: yaml
  label: NetBox Labs Dcim API
  slug: netbox-labs-dcim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-dcim-api-openapi.yml
- filename: netbox-labs-extras-api-openapi.yml
  format: yaml
  label: NetBox Labs Extras API
  slug: netbox-labs-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-extras-api-openapi.yml
- filename: netbox-labs-ipam-api-openapi.yml
  format: yaml
  label: NetBox Labs Ipam API
  slug: netbox-labs-ipam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-ipam-api-openapi.yml
- filename: netbox-labs-schema-api-openapi.yml
  format: yaml
  label: NetBox Labs Schema API
  slug: netbox-labs-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-schema-api-openapi.yml
- filename: netbox-labs-status-api-openapi.yml
  format: yaml
  label: NetBox Labs Status API
  slug: netbox-labs-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-status-api-openapi.yml
- filename: netbox-labs-tenancy-api-openapi.yml
  format: yaml
  label: NetBox Labs Tenancy API
  slug: netbox-labs-tenancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-tenancy-api-openapi.yml
- filename: netbox-labs-users-api-openapi.yml
  format: yaml
  label: NetBox Labs Users API
  slug: netbox-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-users-api-openapi.yml
- filename: netbox-labs-virtualization-api-openapi.yml
  format: yaml
  label: NetBox Labs Virtualization API
  slug: netbox-labs-virtualization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-virtualization-api-openapi.yml
- filename: netbox-labs-vpn-api-openapi.yml
  format: yaml
  label: NetBox Labs Vpn API
  slug: netbox-labs-vpn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-vpn-api-openapi.yml
- filename: netbox-labs-wireless-api-openapi.yml
  format: yaml
  label: NetBox Labs Wireless API
  slug: netbox-labs-wireless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netbox-labs/openapi/netbox-labs-wireless-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: netboxlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - slack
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
- cert_expires: Feb 25 18:01:15 2027 GMT
  host: netboxlabs.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NetBox Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetBox Labs, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NetBox Labs
provider_slug: netbox-labs
slug: netbox-labs-domain-security
source_filename: netbox-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netboxlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:01:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: demo.netbox.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:46:33 2027 GMT\n  hsts: false\ndomains:\n- domain: netboxlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: netbox.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netbox-labs/security/netbox-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Networking
- DCIM
- IPAM
- Infrastructure
- Source of Truth
- Network Automation
- OpenAPI
- MCP
---
