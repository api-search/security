---
api_specs:
- filename: rhel-advisories-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Advisories API
  slug: rhel-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-advisories-api-openapi.yml
- filename: rhel-oval-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux OVAL API
  slug: rhel-oval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-oval-api-openapi.yml
- filename: rhel-subscriptions-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Subscriptions API
  slug: rhel-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-subscriptions-api-openapi.yml
- filename: rhel-systems-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Systems API
  slug: rhel-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-systems-api-openapi.yml
- filename: rhel-cves-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux CV Es API
  slug: rhel-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-cves-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:it-cert-admin@redhat.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: redhat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: access.redhat.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.redhat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.access.redhat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Red Hat Enterprise Linux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Red Hat Enterprise Linux, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Red Hat Enterprise Linux
provider_slug: rhel
slug: rhel-domain-security
source_filename: rhel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: access.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: www.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.access.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: redhat.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:it-cert-admin@redhat.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rhel/security/rhel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Compliance
- Enterprise
- Linux
- Operating System
- Red Hat
- RHEL
- Security
- Subscription Management
- Vulnerability Management
---
