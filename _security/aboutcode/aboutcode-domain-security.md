---
api_specs:
- filename: aboutcode-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Advisories API
  slug: aboutcode-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-advisories-api-openapi.yml
- filename: aboutcode-affected-by-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Affected By Advisories API
  slug: aboutcode-affected-by-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-affected-by-advisories-api-openapi.yml
- filename: aboutcode-fixing-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Fixing Advisories API
  slug: aboutcode-fixing-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-fixing-advisories-api-openapi.yml
- filename: aboutcode-from-purl-api-openapi.yml
  format: yaml
  label: AboutCode From Purl API
  slug: aboutcode-from-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-from-purl-api-openapi.yml
- filename: aboutcode-package-types-api-openapi.yml
  format: yaml
  label: AboutCode Package Types API
  slug: aboutcode-package-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-package-types-api-openapi.yml
- filename: aboutcode-resources-api-openapi.yml
  format: yaml
  label: AboutCode Resources API
  slug: aboutcode-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-resources-api-openapi.yml
- filename: aboutcode-to-purl-api-openapi.yml
  format: yaml
  label: AboutCode To Purl API
  slug: aboutcode-to-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-to-purl-api-openapi.yml
- filename: aboutcode-users-api-openapi.yml
  format: yaml
  label: AboutCode Users API
  slug: aboutcode-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-users-api-openapi.yml
- filename: aboutcode-validate-api-openapi.yml
  format: yaml
  label: AboutCode Validate API
  slug: aboutcode-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-validate-api-openapi.yml
- filename: aboutcode-packages-api-openapi.yml
  format: yaml
  label: AboutCode Packages API
  slug: aboutcode-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-packages-api-openapi.yml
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
  domain: aboutcode.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 23:12:04 2027 GMT
  host: aboutcode.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: vulnerablecode.readthedocs.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 15 22:03:29 2027 GMT
  host: public.vulnerablecode.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AboutCode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AboutCode, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AboutCode
provider_slug: aboutcode
slug: aboutcode-domain-security
source_filename: aboutcode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aboutcode.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:12:04 2027 GMT\n  hsts: false\n- host: vulnerablecode.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.vulnerablecode.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:03:29 2027 GMT\n  hsts: false\ndomains:\n- domain: aboutcode.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aboutcode/security/aboutcode-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Open Source
- Software Composition Analysis
- Vulnerabilities
- Licenses
- Package URL
- SBOM
- Security
---
