---
api_specs:
- filename: nearbypermits-com-address-api-openapi.yml
  format: yaml
  label: Nearby Permits Address API
  slug: nearbypermits-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-address-api-openapi.yml
- filename: nearbypermits-com-cities-api-openapi.yml
  format: yaml
  label: Nearby Permits Cities API
  slug: nearbypermits-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-cities-api-openapi.yml
- filename: nearbypermits-com-near-api-openapi.yml
  format: yaml
  label: Nearby Permits Near API
  slug: nearbypermits-com-near-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-near-api-openapi.yml
- filename: nearbypermits-com-permit-api-openapi.yml
  format: yaml
  label: Nearby Permits Permit API
  slug: nearbypermits-com-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-permit-api-openapi.yml
- filename: nearbypermits-com-recent-api-openapi.yml
  format: yaml
  label: Nearby Permits Recent API
  slug: nearbypermits-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearbypermits-com/openapi/nearbypermits-com-recent-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nearbypermits.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 06:07:13 2027 GMT
  host: nearbypermits.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nearby Permits Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nearby Permits, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nearby Permits
provider_slug: nearbypermits-com
slug: nearbypermits-com-domain-security
source_filename: nearbypermits-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nearbypermits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:07:13 2027 GMT\n  hsts: null\ndomains:\n- domain: nearbypermits.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nearbypermits-com/security/nearbypermits-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Permits
- Construction
---
