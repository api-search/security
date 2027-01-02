---
api_specs:
- filename: aruba-access-points-api-openapi.yml
  format: yaml
  label: Aruba Access Points API
  slug: aruba-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruba/openapi/aruba-access-points-api-openapi.yml
- filename: aruba-devices-api-openapi.yml
  format: yaml
  label: Aruba Devices API
  slug: aruba-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruba/openapi/aruba-devices-api-openapi.yml
- filename: aruba-groups-api-openapi.yml
  format: yaml
  label: Aruba Groups API
  slug: aruba-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruba/openapi/aruba-groups-api-openapi.yml
- filename: aruba-monitoring-api-openapi.yml
  format: yaml
  label: Aruba Monitoring API
  slug: aruba-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruba/openapi/aruba-monitoring-api-openapi.yml
- filename: aruba-sites-api-openapi.yml
  format: yaml
  label: Aruba Sites API
  slug: aruba-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruba/openapi/aruba-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arubanetworks.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: arubanetworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''arubanetwor'
- cert_expires: Feb  4 17:47:07 2027 GMT
  host: developer.arubanetworks.com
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
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.arubanetworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aruba Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aruba, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aruba
provider_slug: aruba
slug: aruba-domain-security
source_filename: aruba-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arubanetworks.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''arubanetwor'\n  hsts: null\n- host: developer.arubanetworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:47:07 2027 GMT\n  hsts: false\n- host: www.arubanetworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: arubanetworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aruba/security/aruba-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud
- Infrastructure
- Network Management
- Networking
- SD-WAN
- Security
- Switches
- Wireless
---
