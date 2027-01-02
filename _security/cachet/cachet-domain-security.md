---
api_specs:
- filename: cachet-connect-api-openapi.yml
  format: yaml
  label: Cachet Connect API
  slug: cachet-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cachet/openapi/cachet-connect-api-openapi.yml
- filename: cachet-gig-events-api-openapi.yml
  format: yaml
  label: Cachet Gig-Events API
  slug: cachet-gig-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cachet/openapi/cachet-gig-events-api-openapi.yml
- filename: cachet-user-api-openapi.yml
  format: yaml
  label: Cachet User API
  slug: cachet-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cachet/openapi/cachet-user-api-openapi.yml
- filename: cachet-vehicle-events-api-openapi.yml
  format: yaml
  label: Cachet Vehicle events API
  slug: cachet-vehicle-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cachet/openapi/cachet-vehicle-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:devs@cachet.me"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cachet.me
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  8 22:37:31 2027 GMT
  host: cachet.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: docs.cachet.me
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
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: partners.cachet.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cachet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cachet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cachet
provider_slug: cachet
slug: cachet-domain-security
source_filename: cachet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cachet.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:37:31 2027 GMT\n  hsts: false\n- host: docs.cachet.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: false\n- host: partners.cachet.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cachet.me\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:devs@cachet.me\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n\
  \  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cachet/security/cachet-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Insurance
- Insurtech
- Mobility
- Gig Economy
- Car Sharing
- Embedded Insurance
- Event
---
