# Releasing Vox-Unbound binaries with matching source

Use this procedure for each original or derivative Vox-Unbound release that relies on Mobile Store Distribution and Installation Exception 1.0. Follow the retained GPLv3 obligations and confirm that the release's coverage and rights-holder authorizations are recorded in [LICENSING.md](../LICENSING.md). The repository currently contains project documentation. The application, packaging, and accessible release interface still need to be implemented.

## 1. Identify the released source

Record the application version, build identifier, and exact source revision. Use an immutable revision or a release tag managed so it stays fixed. Identify the full commit in the release record where available.

Prepare an explicit Corresponding Source archive for the release and verify that it includes all required materials.

- All project source and modifications corresponding to the binary.
- Build and packaging scripts, wrappers, configuration, required entitlement declarations, and relevant dependency lockfiles.
- Build instructions and toolchain versions in [BUILDING.md](../BUILDING.md).
- Submodule contents, Git LFS objects, generated-source inputs, and generation procedures where used.
- Source for included components when required by the GPLv3 Corresponding Source definition, together with their notices.
- The GPLv3 license, exception text, and applicable copyright and third-party notices.

Review the definition of Corresponding Source in [GPLv3 section 1](../LICENSE) and record any exclusions that apply, such as System Libraries and certain unmodified general-purpose tools.

## 2. Verify a build from the archive

Extract the source archive into a clean working location and follow [BUILDING.md](../BUILDING.md). Record the environment, commands, and outputs. Resolve missing ordinary build inputs before publishing the binary.

Include the corresponding application code, entitlement declarations, configuration, and other ordinary build inputs. Identify any private production credentials and platform authorization secrets separately. Document local developer signing where used and record expected differences caused by private production signatures, encryption, or store-generated metadata.

## 3. Publish release-specific source links

Publish the explicit source archive and identify the source commit in the release notes or accompanying manifest. If GitHub hosts the release, attach the archive as a release asset. Publish or include the matching build instructions. Record the archive URL and the build-instructions URL or path within the archive in the source notice.

Give recipients access at no additional charge and on terms consistent with GPLv3. Keep the source and build materials available as required by the distribution method used under [GPLv3 section 6](../LICENSE). When section 6(d) applies, provide clear directions next to the binary download identifying where to find the corresponding source.

## 4. Package the source notice and licenses

Fill the [source notice template](../release-content/source/SOURCE.txt) with the release’s actual values. For a derivative release, use the canonical public HTTPS repository URL for that release. Confirm the base license against the release’s grants and use the revision of `LICENSING.md` in the matching archive for the coverage reference. Remove the template heading before packaging the completed notice. Place the following files in the application’s logical content directory.

| Packaged relative path | Source |
|---|---|
| `content/source/SOURCE.txt` | Completed release-specific notice. |
| `content/source/LICENSE.txt` | Exact copy of the repository’s [GPLv3 license](../LICENSE). |
| `content/source/MOBILE-STORE-EXCEPTION.md` | Exact [exception text](../MOBILE-STORE-EXCEPTION.md) applying to the release. |
| `content/source/THIRD_PARTY_NOTICES.md` | Applicable [release notices](../THIRD_PARTY_NOTICES.md), with any additionally required license files. |

Use the platform-appropriate physical resource path. The app must present these documents through its own accessible **Content → License and Source** view. Implement and verify voice access as described in the [Vox-Unbound feature reference](google_android_voice_interface_features.md). Users must be able to read and retrieve the notice and follow its release-specific source link from that view.

The source archive may be hosted separately. Ship the notice and license files with the release, and include the notice template, generation procedure, and required release metadata inputs in the Corresponding Source if the build generates the notice. Supply the exact source revision after committing the sources, and record any archive checksum in release metadata or in the notice after the archive is created.

## 5. Record and verify the release

Record these items in the release notes or an accompanying release manifest.

- Application version and build identifier.
- Source revision and archive URL.
- Matching build-instructions location.
- Binary and source-archive checksums where used.
- Applicable exception version and licensing-document revision.

Open the source notice from the packaged application and verify that users can retrieve the matching archive without extra payment or incompatible terms. Verify that the build-instructions URL or archive path in that notice leads to the instructions for the same release. Confirm that the app exposes the notice and licenses through its own accessible content interface and that the packaged license and exception match the adopted repository versions.

Retain earlier release archives and repair broken source links. Keep each binary associated with its own release archive.
