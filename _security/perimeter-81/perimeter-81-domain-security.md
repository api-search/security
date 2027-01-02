---
api_specs:
- filename: perimeter-81-application-api-openapi.yml
  format: yaml
  label: Perimeter 81 Application API
  slug: perimeter-81-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-application-api-openapi.yml
- filename: perimeter-81-enhanced-networks-api-openapi.yml
  format: yaml
  label: Perimeter 81 Enhanced Networks API
  slug: perimeter-81-enhanced-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-enhanced-networks-api-openapi.yml
- filename: perimeter-81-enhanced-regions-api-openapi.yml
  format: yaml
  label: Perimeter 81 Enhanced Regions API
  slug: perimeter-81-enhanced-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-enhanced-regions-api-openapi.yml
- filename: perimeter-81-enhanced-route-tables-api-openapi.yml
  format: yaml
  label: Perimeter 81 Enhanced Route Tables API
  slug: perimeter-81-enhanced-route-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-enhanced-route-tables-api-openapi.yml
- filename: perimeter-81-enhanced-tunnels-api-openapi.yml
  format: yaml
  label: Perimeter 81 Enhanced Tunnels API
  slug: perimeter-81-enhanced-tunnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-enhanced-tunnels-api-openapi.yml
- filename: perimeter-81-firewall-policy-api-openapi.yml
  format: yaml
  label: Perimeter 81 Firewall Policy API
  slug: perimeter-81-firewall-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-firewall-policy-api-openapi.yml
- filename: perimeter-81-gateways-api-openapi.yml
  format: yaml
  label: Perimeter 81 Gateways API
  slug: perimeter-81-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-gateways-api-openapi.yml
- filename: perimeter-81-ipsec-redundant-api-openapi.yml
  format: yaml
  label: Perimeter 81 IPSec-Redundant API
  slug: perimeter-81-ipsec-redundant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-ipsec-redundant-api-openapi.yml
- filename: perimeter-81-ipsec-single-api-openapi.yml
  format: yaml
  label: Perimeter 81 IPSec-Single API
  slug: perimeter-81-ipsec-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-ipsec-single-api-openapi.yml
- filename: perimeter-81-networks-api-openapi.yml
  format: yaml
  label: Perimeter 81 Networks API
  slug: perimeter-81-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-networks-api-openapi.yml
- filename: perimeter-81-objects-addresses-api-openapi.yml
  format: yaml
  label: Perimeter 81 Objects Addresses API
  slug: perimeter-81-objects-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-objects-addresses-api-openapi.yml
- filename: perimeter-81-objects-services-api-openapi.yml
  format: yaml
  label: Perimeter 81 Objects Services API
  slug: perimeter-81-objects-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-objects-services-api-openapi.yml
- filename: perimeter-81-openvpn-api-openapi.yml
  format: yaml
  label: Perimeter 81 OpenVPN API
  slug: perimeter-81-openvpn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-openvpn-api-openapi.yml
- filename: perimeter-81-regions-api-openapi.yml
  format: yaml
  label: Perimeter 81 Regions API
  slug: perimeter-81-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-regions-api-openapi.yml
- filename: perimeter-81-route-table-api-openapi.yml
  format: yaml
  label: Perimeter 81 Route Table API
  slug: perimeter-81-route-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-route-table-api-openapi.yml
- filename: perimeter-81-standard-networks-api-openapi.yml
  format: yaml
  label: Perimeter 81 Standard Networks API
  slug: perimeter-81-standard-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-standard-networks-api-openapi.yml
- filename: perimeter-81-wireguard-api-openapi.yml
  format: yaml
  label: Perimeter 81 Wireguard API
  slug: perimeter-81-wireguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perimeter-81/openapi/perimeter-81-wireguard-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: perimeter81.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jun 26 06:37:40 2027 GMT
  host: www.perimeter81.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: support.perimeter81.com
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
- cert_expires: Jun 22 15:20:22 2027 GMT
  host: api.perimeter81.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Perimeter 81 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perimeter 81, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Perimeter 81
provider_slug: perimeter-81
slug: perimeter-81-domain-security
source_filename: perimeter-81-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.perimeter81.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 06:37:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.perimeter81.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: false\n- host: api.perimeter81.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 15:20:22 2027 GMT\n  hsts: null\ndomains:\n- domain: perimeter81.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\
  \n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perimeter-81/security/perimeter-81-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- SASE
- Zero Trust
- Networking
- VPN
- ZTNA
- Security
- Cloud Security
---
