---
api_specs:
- filename: origami-entreprises-fr-alertes-webhooks-api-openapi.yml
  format: yaml
  label: Origami Entreprises Alertes (webhooks) API
  slug: origami-entreprises-fr-alertes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-alertes-webhooks-api-openapi.yml
- filename: origami-entreprises-fr-dirigeant-api-openapi.yml
  format: yaml
  label: Origami Entreprises Dirigeant API
  slug: origami-entreprises-fr-dirigeant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-dirigeant-api-openapi.yml
- filename: origami-entreprises-fr-entreprise-api-openapi.yml
  format: yaml
  label: Origami Entreprises Entreprise API
  slug: origami-entreprises-fr-entreprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-entreprise-api-openapi.yml
- filename: origami-entreprises-fr-entreprises-api-openapi.yml
  format: yaml
  label: Origami Entreprises Entreprises API
  slug: origami-entreprises-fr-entreprises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-entreprises-api-openapi.yml
- filename: origami-entreprises-fr-suggestions-api-openapi.yml
  format: yaml
  label: Origami Entreprises Suggestions API
  slug: origami-entreprises-fr-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-suggestions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: origami-entreprises.fr
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 00:40:11 2027 GMT
  host: origami-entreprises.fr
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Origami Entreprises Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Origami Entreprises, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Origami Entreprises
provider_slug: origami-entreprises-fr
slug: origami-entreprises-fr-domain-security
source_filename: origami-entreprises-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: origami-entreprises.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:40:11 2027 GMT\n  hsts: false\ndomains:\n- domain: origami-entreprises.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/origami-entreprises-fr/security/origami-entreprises-fr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- French
- Business
---
