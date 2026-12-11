# Applying the mobile-store exception to Vox-Unbound

## 1. Establish the current license and covered material

The [Android requirements draft](google_android_voice_interface_features.md) selects GPL version 3 only for the intended release model. Keep the existing GPLv3 license text intact. Review existing license notices and source headers for the files under consideration and preserve any GPLv3-or-later grants. See [GPLv3 sections 2 and 14](../LICENSE).

Identify project-owned files, outside contributions, upstream code, generated files, and assets. The [coverage table](../LICENSING.md#covered-material-and-authority) includes only material authorized to receive the additional permission.

## 2. Record authority to grant the exception

Obtain permission from existing contributors or other rights holders where needed. Keep the record, link it from the coverage table, and identify the exact exception revision or hash used in the grant. The [contribution policy](../CONTRIBUTING.md) governs submissions made under its terms.

For an existing contribution, the rights holder can use the following statement after supplying their name, the paths or portions they authorize, and the relevant revisions.

> I, [rights holder], confirm that I own or am authorized to license [material and source revision] in Vox-Unbound. I grant Mobile Store Distribution and Installation Exception 1.0, as contained in MOBILE-STORE-EXCEPTION.md at [exception revision or hash], as an additional permission for that material under GNU GPL version 3. This grant preserves all license permissions already given. I retain copyright unless a separate agreement states otherwise.

## 3. Install the license files

1. Keep the full GPLv3 text in [LICENSE](../LICENSE) and the exception in [MOBILE-STORE-EXCEPTION.md](../MOBILE-STORE-EXCEPTION.md). The operative sections 1–6 are copied unchanged from the supplied draft. Review this text before adoption.
2. Update [LICENSING.md](../LICENSING.md) with the authorized scope and [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) with actual distributed components and applicable notices.
3. Keep the [contribution policy](../CONTRIBUTING.md) and [pull-request checklist](../.github/PULL_REQUEST_TEMPLATE.md) consistent with the adopted terms.
4. Complete [BUILDING.md](../BUILDING.md) for the release and follow [the release procedure](RELEASING_SOURCE.md).

## 4. Mark the authorized source files

Preserve copyright and license notices. Add an exception notice to each authorized source file using that language’s comment syntax. For mixed-origin files, identify the portions that receive the exception. See [GPLv3 section 7](../LICENSE).

### GPLv3-only example

```text
This file is licensed under the GNU General Public License, version 3 only,
with the additional permission in Mobile Store Distribution and Installation
Exception 1.0. See LICENSE and MOBILE-STORE-EXCEPTION.md in the repository root.
```

### Existing GPLv3-or-later example

```text
This file is licensed under the GNU General Public License, version 3 or,
at your option, any later version. When distributed under GPL version 3,
the additional permission in Mobile Store Distribution and Installation
Exception 1.0 applies to the material authorized to receive it.
See LICENSE, MOBILE-STORE-EXCEPTION.md, and LICENSING.md in the repository root.
```

### SPDX metadata

Retain the accurate SPDX base identifier and record the custom permission in human-readable form alongside it. The following example applies to an authorized file with a GPLv3-only base grant.

```text
SPDX-License-Identifier: GPL-3.0-only
Additional permission: Mobile Store Distribution and Installation Exception
1.0, as provided in MOBILE-STORE-EXCEPTION.md, applies to this authorized file.
```

If project tooling requires a single machine-readable expression, define and validate a custom combined license reference in that tooling. Reserve registered exception identifiers for their actual SPDX meanings.

## 5. Update the README license section

Keep the [README license section](../README.md#license) consistent with the recorded scope, base-license version, and adoption status in [LICENSING.md](../LICENSING.md).

## 6. Review and commit the adoption

- Verify the covered paths against the permission records and preserve existing grants and applicable copyright notices.
- Verify that each distributed dependency permits the full GPLv3-plus-exception model.
- Record the effective source revision in the coverage record. Use an identifiable revision or tag rather than a self-referential commit hash.
- Review the diff and commit the adopted licensing documents with the authorized source-header updates.
- Complete the [release procedure](RELEASING_SOURCE.md) before distributing a binary under the exception.
