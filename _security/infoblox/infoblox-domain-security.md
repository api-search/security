---
api_specs:
- filename: infoblox-dhcp-api-openapi.yml
  format: yaml
  label: Infoblox DHCP API
  slug: infoblox-dhcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoblox/openapi/infoblox-dhcp-api-openapi.yml
- filename: infoblox-dns-records-api-openapi.yml
  format: yaml
  label: Infoblox DNS Records API
  slug: infoblox-dns-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoblox/openapi/infoblox-dns-records-api-openapi.yml
- filename: infoblox-dns-zones-api-openapi.yml
  format: yaml
  label: Infoblox DNS Zones API
  slug: infoblox-dns-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoblox/openapi/infoblox-dns-zones-api-openapi.yml
- filename: infoblox-grid-api-openapi.yml
  format: yaml
  label: Infoblox Grid API
  slug: infoblox-grid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoblox/openapi/infoblox-grid-api-openapi.yml
- filename: infoblox-ip-address-management-api-openapi.yml
  format: yaml
  label: Infoblox IP Address Management API
  slug: infoblox-ip-address-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoblox/openapi/infoblox-ip-address-management-api-openapi.yml
- filename: infoblox-networks-api-openapi.yml
  format: yaml
  label: Infoblox Networks API
  slug: infoblox-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoblox/openapi/infoblox-networks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "starfieldtech.org"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  - 0 issue "digicert.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: infoblox.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 03:33:32 2027 GMT
  host: www.infoblox.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: csp.infoblox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:40:33 2027 GMT
  host: docs.infoblox.com
  hsts: true
  hsts_max_age: 34560000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Infoblox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infoblox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Infoblox
provider_slug: infoblox
slug: infoblox-domain-security
source_filename: infoblox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infoblox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:33:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: csp.infoblox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.infoblox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:40:33 2027 GMT\n  hsts: true\n  hsts_max_age: 34560000\ndomains:\n- domain: infoblox.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"starfieldtech.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n \
  \ - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infoblox/security/infoblox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud
- DDI
- DHCP
- DNS
- IPAM
- Network Management
- Security
- Threat Intelligence
---
