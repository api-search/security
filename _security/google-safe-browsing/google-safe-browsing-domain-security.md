---
api_specs:
- filename: google-safe-browsing-hashes-api-openapi.yml
  format: yaml
  label: Google Safe Browsing Hashes API
  slug: google-safe-browsing-hashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-hashes-api-openapi.yml
- filename: google-safe-browsing-hashlist-api-openapi.yml
  format: yaml
  label: Google Safe Browsing Hash List API
  slug: google-safe-browsing-hashlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-hashlist-api-openapi.yml
- filename: google-safe-browsing-hashlists-api-openapi.yml
  format: yaml
  label: Google Safe Browsing Hash Lists API
  slug: google-safe-browsing-hashlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-hashlists-api-openapi.yml
- filename: google-safe-browsing-projects-api-openapi.yml
  format: yaml
  label: Google Safe Browsing Projects API
  slug: google-safe-browsing-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-projects-api-openapi.yml
- filename: google-safe-browsing-threatlists-api-openapi.yml
  format: yaml
  label: Google Safe Browsing Threat Lists API
  slug: google-safe-browsing-threatlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-threatlists-api-openapi.yml
- filename: google-safe-browsing-uris-api-openapi.yml
  format: yaml
  label: Google Safe Browsing Uris API
  slug: google-safe-browsing-uris-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-uris-api-openapi.yml
- filename: google-safe-browsing-urls-api-openapi.yml
  format: yaml
  label: Google Safe Browsing URLs API
  slug: google-safe-browsing-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-safe-browsing/openapi/google-safe-browsing-urls-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: googleapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 22 08:37:03 2027 GMT
  host: www.google.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: developers.google.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: safebrowsing.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Safe Browsing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Safe Browsing, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Safe Browsing
provider_slug: google-safe-browsing
slug: google-safe-browsing-domain-security
source_filename: google-safe-browsing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.google.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:37:03 2027 GMT\n  hsts: false\n- host: developers.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: safebrowsing.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-safe-browsing/security/google-safe-browsing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Google
- Malware
- Safe Browsing
- Security
- Threats
- URLs
---
