# Hosted services and data terms

This page explains the boundary between the GoVisit Toolkit's software license
and the terms for accessing GoVisit-hosted services and using returned data.
It is a scope notice, not a replacement for the linked service or data terms.

## Toolkit materials

The repository's code, skills, scripts, schemas, documentation, examples, and
reference implementations are covered by the [GoVisit Toolkit v0.2.4 MIT License](https://github.com/inhotel-io/govisit-toolkit/blob/v0.2.4/LICENSE), except
where material is explicitly identified as third-party or separately licensed.
MIT permits reuse, modification, redistribution, and commercial use subject to
its copyright and license notice requirements.

The repository license covers the files provided here. It does not grant a right
to use GoVisit branding as your own or suggest endorsement by GoVisit or inHotel.
Third-party notices and licenses must remain attached to the material they cover.

## Hosted read services and GoVisit Data

Access to GoVisit-hosted search, public read APIs, WebMCP tools, and use of returned
GoVisit Data are governed by the authoritative
[GoVisit Data Use License](https://govisit.ai/en/docs/general/data-use-license),
including its rules on permitted purposes, attribution, retention, third-party
content, and separate agreements for certain uses.

Those conditions apply when using a toolkit client or skill to access the hosted
service. Modifying or redistributing that client does not change the service's
access conditions or grant rights in returned data.

Repository schemas describe interfaces and are MIT-licensed unless labeled
otherwise. Reusing a schema does not grant access to the corresponding service
or change the terms governing responses obtained from it.

The Data Use License does not impose additional conditions on reuse of the
MIT-licensed toolkit files themselves. It governs the separately provided
GoVisit-hosted read services and GoVisit Data within its stated scope.

### Attribution and source terms

When communicating or displaying GoVisit Data, follow the exact attribution
requirements in the Data Use License and preserve source-specific credits and
rights notices. The required GoVisit attribution is:

> Source: [GoVisit](https://govisit.ai), a platform operated by
> [inHotel Sàrl](https://inhotel.io).

Third-party content does not acquire an MIT license because a GoVisit tool returns
it. Use identified pass-through content only under its stated source license and
the applicable service conditions. The Data Use License grants only the rights
described in that license; public availability alone is not a redistribution grant.

### Capacity and access

The MIT license provides no hosted-service quota, uptime commitment, bulk-access
entitlement, or exemption from published request limits. Follow documented limits,
rate-limit responses, and applicable account-specific conditions. Do not evade
technical controls or share access credentials.

## Authoring, recommendations, and publication

Reusing authoring code or generating a local draft does not grant permission to
submit it to a hosted endpoint or publish changes. Hosted authoring is subject to
the applicable service/submission terms and server-side authentication and
authorization, including current OU or resource permissions and any required
verification or entitlement.

The public read-service Data Use License is not itself a grant of editing
authority. Read access, recommendation submission, and publication are distinct
permissions; the applicable interface determines which are available.

Business information, destination content, and other material submitted through
a service are governed by the applicable submission terms and rights held by the
contributor. Such submissions and the associated GoVisit records do not become
MIT-licensed merely because an MIT-licensed tool was used to prepare or submit
them. This scope notice does not grant inHotel new rights in user submissions.

## Examples, fixtures, and contributions

Prefer clearly labeled synthetic data for examples and tests. Do not add live
service responses, datasets, media, or other external content unless you have the
necessary rights and can meet the applicable retention and redistribution terms.

Identify separately licensed material and its source in an accompanying notice
or license file. Keep its licensing distinct from the MIT-licensed toolkit code.
Never include credentials, personal information, or confidential business data in
public contributions.

For uses requiring a separate agreement, follow the contact guidance in the
[GoVisit Data Use License](https://govisit.ai/en/docs/general/data-use-license).
