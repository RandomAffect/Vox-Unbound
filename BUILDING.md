# Building Vox-Unbound

Vox-Unbound currently contains project documentation. Application source, build configuration, and release artifacts are pending. The release-specific build guide must document and verify the procedure below once the application can be built.

## Release identity

Record the application version, build identifier, exact source revision or protected release tag, Corresponding Source archive URL, and intended package variants.

## Build environment

List the supported operating system and the exact versions or supported ranges for the language runtime or compiler, platform SDK and build tools, build system and wrapper, and other required tools. Include installation or acquisition instructions for each.

## Obtain and prepare the source

Document how to obtain and prepare the archive. Include submodules, Git LFS objects, generated code inputs, build-time downloads, and dependency lockfiles where used. Identify required dependency source and preserve its license notices. Include ordinary configuration and required entitlement declarations.

## Configure and build

Provide the configuration steps, exact commands, and output locations for the release variants. Document every required build input, including a way to build without private production credentials. If the application uses a remote service, identify the configuration needed to compile and the credentials needed to run that service.

## Local signing and package differences

Document ordinary developer signing for a locally built package and any expected differences caused by production signatures, store encryption, or store-generated metadata. Include the source and ordinary build inputs needed to produce the corresponding application code.

## Build verification record

Build from the matching archive in a clean working location. Record the archive or revision, environment, commands, result, output identifiers, and any known limitations. Complete the build guide and verification before publishing a binary under the exception. Follow the [release guide](docs/RELEASING_SOURCE.md) for source and notice packaging.
