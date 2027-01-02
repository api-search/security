---
api_specs:
- filename: spaceship-async-operations-api-openapi.yml
  format: yaml
  label: Spaceship Async Operations API
  slug: spaceship-async-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-async-operations-api-openapi.yml
- filename: spaceship-contacts-api-openapi.yml
  format: yaml
  label: Spaceship Contacts API
  slug: spaceship-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-contacts-api-openapi.yml
- filename: spaceship-contacts-attributes-api-openapi.yml
  format: yaml
  label: Spaceship Contacts attributes API
  slug: spaceship-contacts-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-contacts-attributes-api-openapi.yml
- filename: spaceship-dns-records-api-openapi.yml
  format: yaml
  label: Spaceship DNS records API
  slug: spaceship-dns-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-dns-records-api-openapi.yml
- filename: spaceship-domain-availability-api-openapi.yml
  format: yaml
  label: Spaceship Domain Availability API
  slug: spaceship-domain-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-domain-availability-api-openapi.yml
- filename: spaceship-domain-management-api-openapi.yml
  format: yaml
  label: Spaceship Domain Management API
  slug: spaceship-domain-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-domain-management-api-openapi.yml
- filename: spaceship-domain-settings-api-openapi.yml
  format: yaml
  label: Spaceship Domain Settings API
  slug: spaceship-domain-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-domain-settings-api-openapi.yml
- filename: spaceship-domain-transfer-api-openapi.yml
  format: yaml
  label: Spaceship Domain Transfer API
  slug: spaceship-domain-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-domain-transfer-api-openapi.yml
- filename: spaceship-personal-nameservers-api-openapi.yml
  format: yaml
  label: Spaceship Personal Nameservers API
  slug: spaceship-personal-nameservers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-personal-nameservers-api-openapi.yml
- filename: spaceship-sellerhub-api-openapi.yml
  format: yaml
  label: Spaceship SellerHub API
  slug: spaceship-sellerhub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceship/openapi/spaceship-sellerhub-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spaceship.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spaceship.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 06:23:22 2027 GMT
  host: www.spaceship.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 04:51:10 2027 GMT
  host: docs.spaceship.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 02:10:30 2027 GMT
  host: spaceship.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spaceship Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spaceship, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spaceship
provider_slug: spaceship
slug: spaceship-domain-security
source_filename: spaceship-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spaceship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:23:22 2027 GMT\n  hsts: null\n- host: docs.spaceship.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:51:10 2027 GMT\n  hsts: false\n- host: spaceship.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:10:30 2027 GMT\n  hsts: null\ndomains:\n- domain: spaceship.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: spaceship.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spaceship/security/spaceship-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Domains
- Domain Registrar
- DNS
- Domain Marketplace
- Nameservers
- WHOIS
- Developer Tools
---
