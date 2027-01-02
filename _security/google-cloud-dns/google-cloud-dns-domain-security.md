---
api_specs:
- filename: google-cloud-dns-changes-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Changes API
  slug: google-cloud-dns-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-changes-api-openapi.yml
- filename: google-cloud-dns-policies-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Policies API
  slug: google-cloud-dns-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-policies-api-openapi.yml
- filename: google-cloud-dns-locations-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Cloud Dns Locations API
  slug: google-cloud-dns-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-locations-api-openapi.yml
- filename: google-cloud-dns-operations-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Cloud Dns Operations API
  slug: google-cloud-dns-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-operations-api-openapi.yml
- filename: google-cloud-dns-projects-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Cloud Dns Projects API
  slug: google-cloud-dns-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-projects-api-openapi.yml
- filename: google-cloud-dns-dnskeys-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Dns Keys API
  slug: google-cloud-dns-dnskeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-dnskeys-api-openapi.yml
- filename: google-cloud-dns-managedzoneoperations-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Managed Zone Operations API
  slug: google-cloud-dns-managedzoneoperations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-managedzoneoperations-api-openapi.yml
- filename: google-cloud-dns-managedzones-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Managed Zones API
  slug: google-cloud-dns-managedzones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-managedzones-api-openapi.yml
- filename: google-cloud-dns-outboundendpoints-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Outbound Endpoints API
  slug: google-cloud-dns-outboundendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-outboundendpoints-api-openapi.yml
- filename: google-cloud-dns-responsepolicies-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Response Policies API
  slug: google-cloud-dns-responsepolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-responsepolicies-api-openapi.yml
- filename: google-cloud-dns-responsepolicyrules-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Response Policy Rules API
  slug: google-cloud-dns-responsepolicyrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-responsepolicyrules-api-openapi.yml
- filename: google-cloud-dns-resource-record-sets-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Resource Record Sets API
  slug: google-cloud-dns-resource-record-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-resource-record-sets-api-openapi.yml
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
  host: cloud.google.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: dns.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Cloud DNS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Cloud DNS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Cloud DNS
provider_slug: google-cloud-dns
slug: google-cloud-dns-domain-security
source_filename: google-cloud-dns-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.google.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:37:03 2027 GMT\n  hsts: false\n- host: cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dns.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-dns/security/google-cloud-dns-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DNS
- Domain Names
- Google Cloud
- Name Resolution
- Networking
---
