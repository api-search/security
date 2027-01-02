---
api_specs:
- filename: badgr-assertions-api-openapi.yml
  format: yaml
  label: Badgr Assertions API
  slug: badgr-assertions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-assertions-api-openapi.yml
- filename: badgr-authentication-api-openapi.yml
  format: yaml
  label: Badgr Authentication API
  slug: badgr-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-authentication-api-openapi.yml
- filename: badgr-backpack-api-openapi.yml
  format: yaml
  label: Badgr Backpack API
  slug: badgr-backpack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-backpack-api-openapi.yml
- filename: badgr-badgeclasses-api-openapi.yml
  format: yaml
  label: Badgr BadgeClasses API
  slug: badgr-badgeclasses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-badgeclasses-api-openapi.yml
- filename: badgr-collections-api-openapi.yml
  format: yaml
  label: Badgr Collections API
  slug: badgr-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-collections-api-openapi.yml
- filename: badgr-issuers-api-openapi.yml
  format: yaml
  label: Badgr Issuers API
  slug: badgr-issuers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-issuers-api-openapi.yml
- filename: badgr-users-api-openapi.yml
  format: yaml
  label: Badgr Users API
  slug: badgr-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgr/openapi/badgr-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: badgr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: badgr.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 24 09:58:54 2027 GMT
  host: badgr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.badgr.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.eu.badgr.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Badgr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Badgr, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Badgr
provider_slug: badgr
slug: badgr-domain-security
source_filename: badgr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: badgr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 09:58:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.badgr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eu.badgr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: badgr.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: badgr.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/badgr/security/badgr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Badges
- Open Badges
- Micro-Credentials
- Credentialing
- Verifiable Credentials
- Education
- Open Source
---
