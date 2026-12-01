% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2017, 2026 embedded brains GmbH & Co. KG
% Copyright (C) 1988, 1998 On-Line Applications Research Corporation (OAR)

% This file is part of the RTEMS quality process and was automatically
% generated.  If you find something that needs to be fixed or
% worded better please post a report or patch to an RTEMS mailing list
% or raise a bug report:
%
% https://www.rtems.org/bugs.html
%
% For information on updating and regenerating please refer to the How-To
% section in the Software Requirements Engineering chapter of the
% RTEMS Software Engineering manual.  The manual is provided as a part of
% a release.  For development sources please refer to the online
% documentation at:
%
% https://docs.rtems.org

(ReqEngSpecificationItems)=

# Specification Items

(ReqEngSpecificationItemHierarchy)=

## Specification Item Hierarchy

The specification item types have the following hierarchy:

- {ref}`SpecTypeRootItemType`

  - {ref}`SpecTypeBuildItemType`

    - {ref}`SpecTypeBuildAdaTestProgramItemType`

    - {ref}`SpecTypeBuildBSPItemType`

    - {ref}`SpecTypeBuildConfigurationFileItemType`

    - {ref}`SpecTypeBuildConfigurationHeaderItemType`

    - {ref}`SpecTypeBuildExtensionItemType`

    - {ref}`SpecTypeBuildGroupItemType`

    - {ref}`SpecTypeBuildLibraryItemType`

    - {ref}`SpecTypeBuildMakeImageItemType`

    - {ref}`SpecTypeBuildObjectsItemType`

    - {ref}`SpecTypeBuildOptionItemType`

    - {ref}`SpecTypeBuildScriptItemType`

    - {ref}`SpecTypeBuildStartFileItemType`

    - {ref}`SpecTypeBuildTestProgramItemType`

  - {ref}`SpecTypeCitationGroupItemType`

  - {ref}`SpecTypeConstraintItemType`

  - {ref}`SpecTypeErrataItemType`

  - {ref}`SpecTypeGlossaryItemType`

    - {ref}`SpecTypeGlossaryGroupItemType`

    - {ref}`SpecTypeGlossaryTermItemType`

  - {ref}`SpecTypeInlineItemType`

  - {ref}`SpecTypeInterfaceItemType`

    - {ref}`SpecTypeApplicationConfigurationGroupItemType`

    - {ref}`SpecTypeApplicationConfigurationOptionItemType`

      - {ref}`SpecTypeApplicationConfigurationFeatureEnableOptionItemType`

      - {ref}`SpecTypeApplicationConfigurationFeatureOptionItemType`

      - {ref}`SpecTypeApplicationConfigurationValueOptionItemType`

    - {ref}`SpecTypeInterfaceCompoundItemType`

    - {ref}`SpecTypeInterfaceDefineItemType`

    - {ref}`SpecTypeInterfaceDomainItemType`

    - {ref}`SpecTypeInterfaceEnumItemType`

    - {ref}`SpecTypeInterfaceEnumeratorItemType`

    - {ref}`SpecTypeInterfaceForwardDeclarationItemType`

    - {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

    - {ref}`SpecTypeInterfaceGroupItemType`

    - {ref}`SpecTypeInterfaceHeaderFileItemType`

    - {ref}`SpecTypeInterfaceTypedefItemType`

    - {ref}`SpecTypeInterfaceUnspecifiedHeaderFileItemType`

    - {ref}`SpecTypeInterfaceUnspecifiedItemType`

    - {ref}`SpecTypeInterfaceVariableItemType`

    - {ref}`SpecTypeRegisterBlockItemType`

  - {ref}`SpecTypeLicenseItemType`

  - {ref}`SpecTypeOrganizationItemType`

  - {ref}`SpecTypePersonItemType`

  - {ref}`SpecTypeProxyItemType`

  - {ref}`SpecTypeReference`

    - {ref}`SpecTypeArticleReference`

    - {ref}`SpecTypeBookReference`

    - {ref}`SpecTypeBookletReference`

    - {ref}`SpecTypeConferenceProceedingsReference`

    - {ref}`SpecTypeInBookReference`

    - {ref}`SpecTypeInCollectionReference`

    - {ref}`SpecTypeInConferenceProceedingsReference`

    - {ref}`SpecTypeManualReference`

    - {ref}`SpecTypeMastersOrPhDThesisReference`

    - {ref}`SpecTypeMiscellaneousReference`

    - {ref}`SpecTypeTechnicalReportReference`

  - {ref}`SpecTypeReferenceLocation`

  - {ref}`SpecTypeRequirementDispositionItemType`

  - {ref}`SpecTypeRequirementItemType`

    - {ref}`SpecTypeFunctionalRequirementItemType`

      - {ref}`SpecTypeActionRequirementItemType`

      - {ref}`SpecTypeFatalErrorRequirementItemType`

      - {ref}`SpecTypeGenericFunctionalRequirementItemType`

    - {ref}`SpecTypeNonFunctionalRequirementItemType`

      - {ref}`SpecTypeDesignGroupRequirementItemType`

      - {ref}`SpecTypeDesignPropertyRequirementItemType`

      - {ref}`SpecTypeDesignTargetItemType`

      - {ref}`SpecTypeECSSAnnexItemType`

      - {ref}`SpecTypeECSSRequirementItemType`

      - {ref}`SpecTypeErrataGroupRequirementItemType`

      - {ref}`SpecTypeGenericNonFunctionalRequirementItemType`

      - {ref}`SpecTypeRuntimeMeasurementEnvironmentItemType`

      - {ref}`SpecTypeRuntimePerformanceRequirementItemType`

      - {ref}`SpecTypeStandardItemType`

  - {ref}`SpecTypeRequirementValidationItemType`

    - {ref}`SpecTypeRequirementValidationMethod`

  - {ref}`SpecTypeRuntimeMeasurementTestItemType`

  - {ref}`SpecTypeRuntimePerformanceLimitsProviderItemType`

  - {ref}`SpecTypeSpecificationItemType`

  - {ref}`SpecTypeStatementOfCompliance`

  - {ref}`SpecTypeTestCaseItemType`

  - {ref}`SpecTypeTestConditionItemType`

  - {ref}`SpecTypeTestProcedureItemType`

  - {ref}`SpecTypeTestSuiteItemType`

  - {ref}`SpecTypeTestTimeoutsItemType`

  - {ref}`SpecTypeToolConfigurationItemType`

  - {ref}`SpecTypeVerificationGroup`

  - {ref}`SpecTypeVerificationItemType`

    - {ref}`SpecTypeCodeCoverageGapVerification`

    - {ref}`SpecTypeTestFailureVerification`

(ReqEngSpecificationItemTypes)=

## Specification Item Types

(SpecTypeRootItemType)=

### Root Item Type

This is the root specification item type.

Specification items consist of a defined set of key-value pairs called
attributes. Each attribute key name shall be a {ref}`SpecTypeName`. Item
attributes may have dictionary, list, integer, floating-point number, and
string values or a combination of them. The format of items is defined by the
type hierarchy rooting in this type.

The `type` attribute allows a specialization into domain-specific type
hierarchies. For example, for a software specification possible type
refinements may be created to specify requirements, specializations of
requirements, interfaces, test suites, test cases, and requirement validations.

The specification items may be stored in or loaded from files in JSON or YAML
format. All explicit attributes shall be specified. The explicit attributes for
this type are:

SPDX-License-Identifier
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseExpression`. It shall
  be the license of the item.

copyrights
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeCopyright`. It shall be the list of copyright statements of the
  item.

enabled-by
: The attribute value shall be an {ref}`SpecTypeEnabledByExpression`. It shall
  define the conditions under which the item is enabled.

links
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeLink`.

type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the item
  type. The selection of types and the level of detail depends on a particular
  standard and product model. We need enough flexibility to be in line with the
  European Cooperation for Space Standardization standard ECSS-E-ST-10-06 and
  possible future applications of other standards. This attribute is used for
  type refinements.

This type is refined by the following types:

- {ref}`SpecTypeBuildItemType`

- {ref}`SpecTypeCitationGroupItemType`

- {ref}`SpecTypeConstraintItemType`

- {ref}`SpecTypeErrataItemType`

- {ref}`SpecTypeGlossaryItemType`

- {ref}`SpecTypeInlineItemType`

- {ref}`SpecTypeInterfaceItemType`

- {ref}`SpecTypeLicenseItemType`

- {ref}`SpecTypeOrganizationItemType`

- {ref}`SpecTypePersonItemType`

- {ref}`SpecTypeProxyItemType`

- {ref}`SpecTypeReference`

- {ref}`SpecTypeReferenceLocation`

- {ref}`SpecTypeRequirementDispositionItemType`

- {ref}`SpecTypeRequirementItemType`

- {ref}`SpecTypeRequirementValidationItemType`

- {ref}`SpecTypeRuntimeMeasurementTestItemType`

- {ref}`SpecTypeRuntimePerformanceLimitsProviderItemType`

- {ref}`SpecTypeSpecificationItemType`

- {ref}`SpecTypeStatementOfCompliance`

- {ref}`SpecTypeTestCaseItemType`

- {ref}`SpecTypeTestConditionItemType`

- {ref}`SpecTypeTestProcedureItemType`

- {ref}`SpecTypeTestSuiteItemType`

- {ref}`SpecTypeTestTimeoutsItemType`

- {ref}`SpecTypeToolConfigurationItemType`

- {ref}`SpecTypeVerificationGroup`

- {ref}`SpecTypeVerificationItemType`

(SpecTypeBuildItemType)=

### Build Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `build`. This set of attributes specifies a build item. Only
the `build-type` attribute is mandatory. The explicit attributes for this type
are:

build-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the build
  item type.

extra-files
: The attribute value shall be a list of strings. If the attribute is present,
  it shall be the list of extra files associated with the item.

This type is refined by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildBSPItemType`

- {ref}`SpecTypeBuildConfigurationFileItemType`

- {ref}`SpecTypeBuildConfigurationHeaderItemType`

- {ref}`SpecTypeBuildExtensionItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildMakeImageItemType`

- {ref}`SpecTypeBuildObjectsItemType`

- {ref}`SpecTypeBuildOptionItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildStartFileItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildAdaTestProgramItemType)=

### Build Ada Test Program Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `ada-test-program`. This set of attributes specifies
an Ada test program executable to build. Test programs may use additional
objects provided by {ref}`SpecTypeBuildObjectsItemType` items. Test programs
have an implicit `enabled-by` attribute value which is controlled by the option
action {ref}`set-test-state <SpecTypeBuildOptionItemType>`. If the test state
is set to `exclude`, then the test program is not built. All explicit
attributes shall be specified. The explicit attributes for this type are:

ada-main
: The attribute value shall be a string. It shall be the path to the Ada main
  body file.

ada-object-directory
: The attribute value shall be a string. It shall be the path to the Ada object
  directory (`-D` option value for `gnatmake`).

adaflags
: The attribute value shall be a list of strings. It shall be a list of options
  for the Ada compiler.

adaincludes
: The attribute value shall be a list of strings. It shall be a list of Ada
  include paths.

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

ldflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildLinkerOption`.

source
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildSource`.

stlib
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildLinkStaticLibraryDirective`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`.

use-after
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseAfterDirective`.

use-before
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseBeforeDirective`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
ada-main: testsuites/ada/samples/hello/hello.adb
ada-object-directory: testsuites/ada/samples/hello
adaflags: []
adaincludes:
- cpukit/include/adainclude
- testsuites/ada/support
build-type: ada-test-program
cflags: []
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
cxxflags: []
enabled-by: true
includes: []
ldflags: []
links: []
source:
- testsuites/ada/samples/hello/init.c
stlib: []
target: testsuites/ada/ada_hello.exe
type: build
use-after: []
use-before: []
```

(SpecTypeBuildBSPItemType)=

### Build BSP Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `bsp`. This set of attributes specifies a base BSP
variant to build. All explicit attributes shall be specified. The explicit
attributes for this type are:

arch
: The attribute value shall be a string. It shall be the target architecture of
  the BSP.

bsp
: The attribute value shall be a string. It shall be the base BSP variant name.

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

family
: The attribute value shall be a string. It shall be the BSP family name. The
  name shall be the last directory of the path to the BSP sources.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

install
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildInstallDirective`.

source
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildSource`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
arch: myarch
bsp: mybsp
build-type: bsp
cflags: []
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
enabled-by: true
family: mybsp
includes: []
install:
- destination: ${BSP_INCLUDEDIR}
  source:
  - bsps/myarch/mybsp/include/bsp.h
  - bsps/myarch/mybsp/include/tm27.h
- destination: ${BSP_INCLUDEDIR}/bsp
  source:
  - bsps/myarch/mybsp/include/bsp/irq.h
- destination: ${BSP_LIBDIR}
  source:
  - bsps/myarch/mybsp/start/linkcmds
links:
- role: build-dependency
  uid: ../../obj
- role: build-dependency
  uid: ../../opto2
- role: build-dependency
  uid: abi
- role: build-dependency
  uid: obj
- role: build-dependency
  uid: ../start
- role: build-dependency
  uid: ../../bspopts
source:
- bsps/myarch/mybsp/start/bspstart.c
type: build
```

(SpecTypeBuildConfigurationFileItemType)=

### Build Configuration File Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `config-file`. This set of attributes specifies a
configuration file placed in the build tree. The configuration file is
generated during the configure command execution and is placed in the build
tree. All explicit attributes shall be specified. The explicit attributes for
this type are:

content
: The attribute value shall be a string. It shall be the content of the
  configuration file. A `${VARIABLE}` substitution is performed during the
  configure command execution using the variables of the configuration set. Use
  `$$` for a plain `$` character. To have all variables from sibling items
  available for substitution it is recommended to link them in the proper
  order.

install-path
: The attribute value shall be a {ref}`SpecTypeBuildInstallPath`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
build-type: config-file
content: |
  # ...
  Name: ${ARCH}-rtems${__RTEMS_MAJOR__}-${BSP_NAME}
  # ...
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
enabled-by: true
install-path: ${PREFIX}/lib/pkgconfig
links: []
target: ${ARCH}-rtems${__RTEMS_MAJOR__}-${BSP_NAME}.pc
type: build
```

(SpecTypeBuildConfigurationHeaderItemType)=

### Build Configuration Header Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `config-header`. This set of attributes specifies
configuration header file. The configuration header file is generated during
configure command execution and is placed in the build tree. All collected
configuration defines are written to the configuration header file during the
configure command execution. To have all configuration defines from sibling
items available it is recommended to link them in the proper order. All
explicit attributes shall be specified. The explicit attributes for this type
are:

guard
: The attribute value shall be a string. It shall be the header guard define.

include-headers
: The attribute value shall be a list of strings. It shall be a list of header
  files to include via `#include <...>`.

install-path
: The attribute value shall be a {ref}`SpecTypeBuildInstallPath`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`.

(SpecTypeBuildExtensionItemType)=

### Build Extension Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `extension`. This set of attributes specifies a build
extension. The build items provided by the extension are only loaded and
accessed if the build extension item is enabled. The following explicit
attributes are mandatory:

- `build-extension-points`

- `build-spec-directories`

The explicit attributes for this type are:

build-extension-points
: The attribute value shall be a list of strings. It shall be the list of UIDs
  associated with build extension points.

build-path-prefix
: The attribute value shall be a string. It shall be the path of a directory
  relative to the top-level directory of the build. The paths of the build
  items of the extension shall be relative to this directory.

build-rules
: The attribute value shall be a {ref}`SpecTypeBuildRules`. It shall be the
  rule lists of the extension. A consumer of the build reads the rule lists of
  its key.

build-spec-directories
: The attribute value shall be a list of strings. It shall be the list of
  directory paths containing the build specification items of the extension.
  The directory paths shall be relative to the directory of the build extension
  item file.

(SpecTypeBuildGroupItemType)=

### Build Group Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `group`. This set of attributes provides a means to
aggregate other build items and modify the build item context which is used by
referenced build items. The `includes`, `ldflags`, `objects`, and `use`
variables of the build item context are updated by the corresponding attributes
of the build group. All explicit attributes shall be specified. The explicit
attributes for this type are:

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

install
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildInstallDirective`.

ldflags
: The attribute value shall be a list of strings. It shall be a list of options
  for the linker. They are used to link executables referenced by this item.

use-after
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseAfterDirective`.

use-before
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseBeforeDirective`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
build-type: group
cflags: []
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
cxxflags: []
enabled-by:
- BUILD_TESTS
- BUILD_SAMPLES
includes:
- testsuites/support/include
install: []
ldflags:
- -Wl,--wrap=printf
- -Wl,--wrap=puts
links:
- role: build-dependency
  uid: ticker
type: build
use-after: []
use-before:
- rtemstest
```

(SpecTypeBuildLibraryItemType)=

### Build Library Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `library`. This set of attributes specifies a static
library. Library items may use additional objects provided by
{ref}`SpecTypeBuildObjectsItemType` items through the build dependency links of
the item. All explicit attributes shall be specified. The explicit attributes
for this type are:

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

install
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildInstallDirective`.

install-path
: The attribute value shall be a {ref}`SpecTypeBuildInstallPath`.

source
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildSource`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`. It shall be the
  name of the static library, e.g. `z` for `libz.a`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
build-type: library
cflags:
- -Wno-pointer-sign
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
cxxflags: []
enabled-by: true
includes:
- cpukit/libfs/src/jffs2/include
install:
- destination: ${BSP_INCLUDEDIR}/rtems
  source:
  - cpukit/include/rtems/jffs2.h
install-path: ${BSP_LIBDIR}
links: []
source:
- cpukit/libfs/src/jffs2/src/build.c
target: jffs2
type: build
```

(SpecTypeBuildMakeImageItemType)=

### Build Make Image Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `mkimage`. This set of attributes specifies a make
image script placed in the build tree. The script is generated during the
configure command execution and is placed in the build tree. It is installed to
a default location. All explicit attributes shall be specified. The explicit
attributes for this type are:

content
: The attribute value shall be a string. It shall be the content of the
  configuration file. A `${VARIABLE}` substitution is performed during the
  configure command execution using the variables of the configuration set. Use
  `$$` for a plain `$` character. To have all variables from sibling items
  available for substitution it is recommended to link them in the proper
  order.

(SpecTypeBuildObjectsItemType)=

### Build Objects Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `objects`. This set of attributes specifies a set of
object files used to build static libraries or test programs. Objects Items
must not be included on multiple paths through the build dependency graph with
identical build options. Violating this can cause race conditions in the build
system due to duplicate installs and multiple instances of build tasks. All
explicit attributes shall be specified. The explicit attributes for this type
are:

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

install
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildInstallDirective`.

source
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildSource`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
build-type: objects
cflags: []
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
cxxflags: []
enabled-by: true
includes: []
install:
- destination: ${BSP_INCLUDEDIR}/bsp
  source:
  - bsps/include/bsp/bootcard.h
  - bsps/include/bsp/default-initial-extension.h
  - bsps/include/bsp/fatal.h
links: []
source:
- bsps/shared/start/bootcard.c
- bsps/shared/rtems-version.c
type: build
```

(SpecTypeBuildOptionItemType)=

### Build Option Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `option`. This set of attributes specifies a build
option. The following explicit attributes are mandatory:

- `actions`

- `default`

- `description`

The explicit attributes for this type are:

actions
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildOptionAction`. Each action operates on the *action value*
  handed over by a previous action and action-specific attribute values. The
  actions pass the processed action value to the next action in the list. The
  first action starts with an action value of `None`. The actions are carried
  out during the configure command execution.

default
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildOptionDefaultValue`. It shall be the list of default
  values of the option. When a default value is needed, the first value on the
  list which is enabled according to the enabled set is choosen. If no value is
  enabled, then the default value is `null`.

description
: The attribute value shall be an optional string. It shall be the description
  of the option.

format
: The attribute value shall be an optional string. It shall be a
  [Python format string](https://docs.python.org/3/library/string.html#formatstrings),
  for example `'{}'` or `'{:#010x}'`.

name
: The attribute value shall be a {ref}`SpecTypeBuildOptionName`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
actions:
- get-integer: null
- define: null
build-type: option
copyrights:
- Copyright (C) 2020, 2022 embedded brains GmbH & Co. KG
default:
- enabled-by:
  - bsps/powerpc/motorola_powerpc
  - m68k/m5484FireEngine
  - powerpc/hsc_cm01
  value: 9600
- enabled-by: m68k/COBRA5475
  value: 19200
- enabled-by: true
  value: 115200
description: |
  Default baud for console and other serial devices.
enabled-by: true
format: '{}'
links: []
name: BSP_CONSOLE_BAUD
type: build
```

(SpecTypeBuildScriptItemType)=

### Build Script Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `script`. This set of attributes specifies a build
script. The optional attributes may be required by commands executed through
the scripts. The following explicit attributes are mandatory:

- `do-build`

- `do-configure`

- `prepare-build`

- `prepare-configure`

The explicit attributes for this type are:

asflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildAssemblerOption`.

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

do-build
: The attribute value shall be an optional string. If this script shall
  execute, then it shall be Python code which is executed via `exec()` in the
  context of the `do_build()` method of the {file}`wscript`. A local variable
  `bld` is available with the `waf` build context. A local variable `bic` is
  available with the build item context.

do-configure
: The attribute value shall be an optional string. If this script shall
  execute, then it shall be Python code which is executed via `exec()` in the
  context of the `do_configure()` method of the {file}`wscript`. A local
  variable `conf` is available with the `waf` configuration context. A local
  variable `cic` is available with the configuration item context.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

ldflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildLinkerOption`.

prepare-build
: The attribute value shall be an optional string. If this script shall
  execute, then it shall be Python code which is executed via `exec()` in the
  context of the `prepare_build()` method of the {file}`wscript`. A local
  variable `bld` is available with the `waf` build context. A local variable
  `bic` is available with the build item context.

prepare-configure
: The attribute value shall be an optional string. If this script shall
  execute, then it shall be Python code which is executed via `exec()` in the
  context of the `prepare_configure()` method of the {file}`wscript`. A local
  variable `conf` is available with the `waf` configuration context. A local
  variable `cic` is available with the configuration item context.

stlib
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildLinkStaticLibraryDirective`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`.

use-after
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseAfterDirective`.

use-before
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseBeforeDirective`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
build-type: script
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
default: null
default-by-variant: []
do-build: |
  bld.install_as(
      "${BSP_LIBDIR}/linkcmds",
      "bsps/" + bld.env.ARCH + "/" + bld.env.BSP_FAMILY +
      "/start/linkcmds." + bld.env.BSP_BASE
  )
do-configure: |
  conf.env.append_value(
      "LINKFLAGS",
      ["-qnolinkcmds", "-T", "linkcmds." + conf.env.BSP_BASE]
  )
enabled-by: true
links: []
prepare-build: null
prepare-configure: null
type: build
```

(SpecTypeBuildStartFileItemType)=

### Build Start File Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `start-file`. This set of attributes specifies a
start file to build. A start file is used to link an executable. All explicit
attributes shall be specified. The explicit attributes for this type are:

asflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildAssemblerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

install-path
: The attribute value shall be a {ref}`SpecTypeBuildInstallPath`.

source
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildSource`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
asflags: []
build-type: start-file
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
enabled-by: true
includes: []
install-path: ${BSP_LIBDIR}
links: []
source:
- bsps/sparc/shared/start/start.S
target: start.o
type: build
```

(SpecTypeBuildTestProgramItemType)=

### Build Test Program Item Type

This type refines the {ref}`SpecTypeBuildItemType` through the `build-type`
attribute if the value is `test-program`. This set of attributes specifies a
test program executable to build. Test programs may use additional objects
provided by {ref}`SpecTypeBuildObjectsItemType` items. Test programs have an
implicit `enabled-by` attribute value which is controlled by the option action
{ref}`set-test-state <SpecTypeBuildOptionItemType>`. If the test state is set
to `exclude`, then the test program is not built. All explicit attributes shall
be specified. The explicit attributes for this type are:

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

cppflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCPreprocessorOption`.

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

features
: The attribute value shall be a string. It shall be the `waf` build features
  for this test program.

includes
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildIncludePath`.

ldflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildLinkerOption`.

source
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildSource`.

stlib
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildLinkStaticLibraryDirective`.

target
: The attribute value shall be a {ref}`SpecTypeBuildTarget`.

use-after
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseAfterDirective`.

use-before
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildUseBeforeDirective`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
build-type: test-program
cflags: []
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
cppflags: []
cxxflags: []
enabled-by: true
features: c cprogram
includes: []
ldflags: []
links: []
source:
- testsuites/samples/ticker/init.c
- testsuites/samples/ticker/tasks.c
stlib: []
target: testsuites/samples/ticker.exe
type: build
use-after: []
use-before: []
```

(SpecTypeCitationGroupItemType)=

### Citation Group Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `citation-group`. This set of attributes specifies a citation
group. Items link to the citation group through links with the
{ref}`SpecTypeCitationGroupMemberLinkRole` to become members of the group.
Items which rely on the cited areas of the members link to the citation group
through links with the {ref}`SpecTypeCitationGroupUserLinkRole`. The following
explicit attributes are mandatory:

- `name`

- `text`

The explicit attributes for this type are:

member-kinds
: The attribute value shall be a list of strings. It shall be the ordered list
  of the kinds which the members of the citation group may have. Each member
  shall have a kind of the list. The members of the citation group are ordered
  by their kind in the order of the list. If the attribute is not present, then
  the members may have any kind or no kind at all.

name
: The attribute value shall be a string. It shall be the human readable name of
  the citation group.

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  describe the purpose of the citation group.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2026 embedded brains GmbH & Co. KG
enabled-by: true
links: []
member-kinds:
- process
- output
name: Unit test validation
text: |
  The validation tests generated from the action requirements test the
  software units.
type: citation-group
```

(SpecTypeConstraintItemType)=

### Constraint Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `constraint`. This set of attributes specifies a constraint.
The enforcement attribute is optional. An absent attribute states nothing about
how a violation is detected. The following explicit attributes are mandatory:

- `rationale`

- `text`

The explicit attributes for this type are:

enforcement
: The attribute value shall be a {ref}`SpecTypeConstraintEnforcement`. If the
  value is present, then it shall state how a violation of the constraint is
  detected.

rationale
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall state the rationale or justification of
  the constraint.

text
: The attribute value shall be a {ref}`SpecTypeRequirementText`. It shall state
  the constraint.

(SpecTypeErrataItemType)=

### Errata Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `errata`. This set of attributes specifies an erratum of a
part. The item identifies the erratum and links to the errata document with the
`reference` role. The errata document states the defect, the affected parts and
the workaround. A validation of an errata group links to the erratum with the
`errata-resolution` role and states the resolution. The erratum is validated if
each errata group which answers for it has a validated resolution of it. All
explicit attributes shall be specified. The explicit attributes for this type
are:

identifier
: The attribute value shall be a string. It shall be the identifier which the
  errata document gives the erratum.

title
: The attribute value shall be a string. It shall be the title which the errata
  document gives the erratum.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2026 embedded brains GmbH & Co. KG
enabled-by: true
identifier: '1'
links:
- role: reference
  uid: /ref/soc/vendor/part/errata-1-0
  location: section 2.1
title: Title of the erratum
type: errata
```

(SpecTypeGlossaryItemType)=

### Glossary Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `glossary`. This set of attributes specifies a glossary item.
All explicit attributes shall be specified. The explicit attributes for this
type are:

glossary-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the glossary
  item type.

This type is refined by the following types:

- {ref}`SpecTypeGlossaryGroupItemType`

- {ref}`SpecTypeGlossaryTermItemType`

(SpecTypeGlossaryGroupItemType)=

### Glossary Group Item Type

This type refines the {ref}`SpecTypeGlossaryItemType` through the
`glossary-type` attribute if the value is `group`. This set of attributes
specifies a glossary group. All explicit attributes shall be specified. The
explicit attributes for this type are:

name
: The attribute value shall be a string. It shall be the human readable name of
  the glossary group.

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  state the requirement for the glossary group.

(SpecTypeGlossaryTermItemType)=

### Glossary Term Item Type

This type refines the {ref}`SpecTypeGlossaryItemType` through the
`glossary-type` attribute if the value is `term`. This set of attributes
specifies a glossary term. All explicit attributes shall be specified. The
explicit attributes for this type are:

term
: The attribute value shall be a string. It shall be the glossary term.

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the definition of the glossary term.

(SpecTypeInlineItemType)=

### Inline Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `inline`. This set of attributes specifies an inline item of a
tool configuration. Generic attributes may be specified. Each generic attribute
key shall be a {ref}`SpecTypeName`. The attribute value may have any type. The
generic attributes are the attributes of the inline item.

(SpecTypeInterfaceItemType)=

### Interface Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `interface`. This set of attributes specifies an interface
specification item. Interface items shall specify the interface of the software
product to other software products and the hardware. Use
{ref}`SpecTypeInterfaceDomainItemType` items to specify interface domains, for
example the {term}`API`, C language, compiler, interfaces to the
implementation, and the hardware. All explicit attributes shall be specified.
The explicit attributes for this type are:

index-entries
: The attribute value shall be a list of strings. It shall be a list of
  additional document index entries. A document index entry derived from the
  interface name is added automatically.

interface-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the interface
  item type.

This type is refined by the following types:

- {ref}`SpecTypeApplicationConfigurationGroupItemType`

- {ref}`SpecTypeApplicationConfigurationOptionItemType`

- {ref}`SpecTypeInterfaceCompoundItemType`

- {ref}`SpecTypeInterfaceDefineItemType`

- {ref}`SpecTypeInterfaceDomainItemType`

- {ref}`SpecTypeInterfaceEnumItemType`

- {ref}`SpecTypeInterfaceEnumeratorItemType`

- {ref}`SpecTypeInterfaceForwardDeclarationItemType`

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

- {ref}`SpecTypeInterfaceGroupItemType`

- {ref}`SpecTypeInterfaceHeaderFileItemType`

- {ref}`SpecTypeInterfaceTypedefItemType`

- {ref}`SpecTypeInterfaceUnspecifiedHeaderFileItemType`

- {ref}`SpecTypeInterfaceUnspecifiedItemType`

- {ref}`SpecTypeInterfaceVariableItemType`

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeApplicationConfigurationGroupItemType)=

### Application Configuration Group Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `appl-config-group`. This set of
attributes specifies an application configuration group. The following explicit
attributes are mandatory:

- `description`

- `name`

- `text`

The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`. It
  shall be the brief description of the application configuration group. If the
  attribute is not present or the value is null, then the description is the
  brief description.

description
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the description of the application configuration group. If the brief
  description is not present and the description has more than one paragraph,
  then an export of the group is an error.

name
: The attribute value shall be a string. It shall be human readable name of the
  application configuration group.

text
: The attribute value shall be a {ref}`SpecTypeRequirementText`. It shall state
  the requirement for the application configuration group.

(SpecTypeApplicationConfigurationOptionItemType)=

### Application Configuration Option Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `appl-config-option`. This set of
attributes specifies an application configuration option. All explicit
attributes shall be specified. The explicit attributes for this type are:

appl-config-option-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  application configuration option type.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be an
  {ref}`SpecTypeApplicationConfigurationOptionName`.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

This type is refined by the following types:

- {ref}`SpecTypeApplicationConfigurationFeatureEnableOptionItemType`

- {ref}`SpecTypeApplicationConfigurationFeatureOptionItemType`

- {ref}`SpecTypeApplicationConfigurationValueOptionItemType`

(SpecTypeApplicationConfigurationFeatureEnableOptionItemType)=

### Application Configuration Feature Enable Option Item Type

This type refines the {ref}`SpecTypeApplicationConfigurationOptionItemType`
through the `appl-config-option-type` attribute if the value is
`feature-enable`. This set of attributes specifies an application configuration
feature enable option.

(SpecTypeApplicationConfigurationFeatureOptionItemType)=

### Application Configuration Feature Option Item Type

This type refines the {ref}`SpecTypeApplicationConfigurationOptionItemType`
through the `appl-config-option-type` attribute if the value is `feature`. This
set of attributes specifies an application configuration feature option. All
explicit attributes shall be specified. The explicit attributes for this type
are:

default
: The attribute value shall be a string. It shall describe what happens if the
  configuration option is undefined.

(SpecTypeApplicationConfigurationValueOptionItemType)=

### Application Configuration Value Option Item Type

This type refines the following types:

- {ref}`SpecTypeApplicationConfigurationOptionItemType` through the
  `appl-config-option-type` attribute if the value is `initializer`

- {ref}`SpecTypeApplicationConfigurationOptionItemType` through the
  `appl-config-option-type` attribute if the value is `integer`

This set of attributes specifies application configuration initializer or
integer option. All explicit attributes shall be specified. The explicit
attributes for this type are:

default-value
: The attribute value shall be an {ref}`SpecTypeIntegerOrString`. It shall
  describe the default value of the application configuration option.

(SpecTypeInterfaceCompoundItemType)=

### Interface Compound Item Type

This type refines the following types:

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `struct`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `union`

This set of attributes specifies a compound (struct or union). All explicit
attributes shall be specified. The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceCompoundMemberDefinitionDirective`.

definition-kind
: The attribute value shall be an
  {ref}`SpecTypeInterfaceCompoundDefinitionKind`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be a string. It shall be the name of the compound
  (struct or union).

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

(SpecTypeInterfaceDefineItemType)=

### Interface Define Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `define`. This set of attributes
specifies a define. All explicit attributes shall be specified. The explicit
attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be an {ref}`SpecTypeInterfaceDefinitionDirective`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be a string. It shall be the name of the define.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

(SpecTypeInterfaceDomainItemType)=

### Interface Domain Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `domain`. This set of attributes
specifies an interface domain. Interface items are placed into domains through
links with the {ref}`SpecTypeInterfacePlacementLinkRole`. All explicit
attributes shall be specified. The explicit attributes for this type are:

description
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the description of the domain

name
: The attribute value shall be a string. It shall be the human readable name of
  the domain.

(SpecTypeInterfaceEnumItemType)=

### Interface Enum Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `enum`. This set of attributes
specifies an enum. The following explicit attributes are mandatory:

- `brief`

- `definition-kind`

- `description`

- `name`

- `notes`

The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition-kind
: The attribute value shall be an {ref}`SpecTypeInterfaceEnumDefinitionKind`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

enumerators
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceEnumEnumerator`. It shall be the list of the
  enumerators which the enum specifies inside its item. The enumerators of the
  links with the {ref}`SpecTypeInterfaceEnumeratorLinkRole` precede them in the
  definition.

name
: The attribute value shall be a string. It shall be the name of the enum.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

(SpecTypeInterfaceEnumeratorItemType)=

### Interface Enumerator Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `enumerator`. This set of attributes
specifies an enumerator. All explicit attributes shall be specified. The
explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be an {ref}`SpecTypeInterfaceDefinitionDirective`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be a string. It shall be the name of the
  enumerator.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

(SpecTypeInterfaceForwardDeclarationItemType)=

### Interface Forward Declaration Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `forward-declaration`. Items of this
type specify a forward declaration. The item shall have exactly one link with
the {ref}`SpecTypeInterfaceTargetLinkRole` to an
{ref}`SpecTypeInterfaceCompoundItemType` item. This link defines the type
declared by the forward declaration.

(SpecTypeInterfaceFunctionOrMacroItemType)=

### Interface Function or Macro Item Type

This type refines the following types:

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `function`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `macro`

This set of attributes specifies a function or a macro. All explicit attributes
shall be specified. The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be an
  {ref}`SpecTypeInterfaceFunctionOrMacroDefinitionDirective`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be a string. It shall be the name of the function
  or macro.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

params
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceParameter`.

return
: The attribute value shall be an {ref}`SpecTypeInterfaceReturnDirective`.

(SpecTypeInterfaceGroupItemType)=

### Interface Group Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `group`. This set of attributes
specifies an interface group. All explicit attributes shall be specified. The
explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

identifier
: The attribute value shall be an {ref}`SpecTypeInterfaceGroupIdentifier`.

name
: The attribute value shall be a string. It shall be the human readable name of
  the interface group.

text
: The attribute value shall be a {ref}`SpecTypeRequirementText`. It shall state
  the requirement for the interface group.

(SpecTypeInterfaceHeaderFileItemType)=

### Interface Header File Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `header-file`. This set of
attributes specifies a header file. The item shall have exactly one link with
the {ref}`SpecTypeInterfacePlacementLinkRole` to an
{ref}`SpecTypeInterfaceDomainItemType` item. This link defines the interface
domain of the header file. The following explicit attributes are mandatory:

- `brief`

- `path`

- `prefix`

The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

path
: The attribute value shall be a string. It shall be the path used to include
  the header file. For example {file}`rtems/confdefs.h`.

prefix
: The attribute value shall be a string. It shall be the prefix directory path
  to the header file in the interface domain. For example
  {file}`cpukit/include`.

(SpecTypeInterfaceTypedefItemType)=

### Interface Typedef Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `typedef`. This set of attributes
specifies a typedef. All explicit attributes shall be specified. The explicit
attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be an {ref}`SpecTypeInterfaceDefinitionDirective`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be a string. It shall be the name of the typedef.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

params
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceParameter`.

return
: The attribute value shall be an {ref}`SpecTypeInterfaceReturnDirective`.

(SpecTypeInterfaceUnspecifiedHeaderFileItemType)=

### Interface Unspecified Header File Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `unspecified-header-file`. This set
of attributes specifies an unspecified header file. Only the `path` attribute
is mandatory. The explicit attributes for this type are:

path
: The attribute value shall be a string. It shall be the path used to include
  the header file. For example {file}`rtems/confdefs.h`.

references
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeExternalReference`.

(SpecTypeInterfaceUnspecifiedItemType)=

### Interface Unspecified Item Type

This type refines the following types:

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-define`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-enum`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-enumerator`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-function`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-group`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-macro`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-object`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-struct`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-typedef`

- {ref}`SpecTypeInterfaceItemType` through the `interface-type` attribute if
  the value is `unspecified-union`

This set of attributes specifies an unspecified interface. Only the `name`
attribute is mandatory. The explicit attributes for this type are:

name
: The attribute value shall be a string. It shall be the name of the
  unspecified interface.

references
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeExternalReference`.

(SpecTypeInterfaceVariableItemType)=

### Interface Variable Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `variable`. This set of attributes
specifies a variable. All explicit attributes shall be specified. The explicit
attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be an {ref}`SpecTypeInterfaceDefinitionDirective`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

name
: The attribute value shall be a string. It shall be the name of the variable.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

(SpecTypeRegisterBlockItemType)=

### Register Block Item Type

This type refines the {ref}`SpecTypeInterfaceItemType` through the
`interface-type` attribute if the value is `register-block`. This set of
attributes specifies a register block. A register block may be used to specify
the interface of devices. Register blocks consist of register block members
specified by the `definition` attribute. Register block members are either
instances of registers specified by the `registers` attribute or instances of
other register blocks specified by links with the
{ref}`SpecTypeRegisterBlockIncludeRole`. A link with the
{ref}`SpecTypeRegisterBlockBaseRole` derives the register block from a base
register block. Registers consists of bit fields (see
{ref}`SpecTypeRegisterBitsDefinition`. The register block members are placed
into the address space of the device relative to the base address of the
register block. Register member offsets and the register block size are
specified in units of the address space granule. The following explicit
attributes are mandatory:

- `brief`

- `definition`

- `description`

- `name`

- `notes`

- `register-block-size`

- `register-prefix`

- `registers`

The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

definition
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterBlockMemberDefinitionDirective`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

identifier
: The attribute value shall be an {ref}`SpecTypeInterfaceGroupIdentifier`. If
  the value is present, then it shall be the identifier of the interface group
  of the register block. A link with the {ref}`SpecTypeRegisterBlockHostRole`
  may state the identifier instead.

name
: The attribute value shall be a string. It shall be the name of the register
  block.

notes
: The attribute value shall be an {ref}`SpecTypeInterfaceNotes`.

offset-prefix
: The attribute value shall be an optional string. If the value is present,
  then it will be used to prefix register offset defines, otherwise the value
  of the `name` attribute will be used.

register-block-group
: The attribute value shall be a string. If the value is present, then it shall
  be the name of the interface group defined for the register block. For the
  group identifier see the `identifier` attribute. A link with the
  {ref}`SpecTypeRegisterBlockHostRole` may state the name instead.

register-block-size
: The attribute value shall be an {ref}`SpecTypeOptionalInteger`. If the value
  is present, then it shall be the size of the register block in units of the
  address space granule. The value shall be present if the `register-domain`
  attribute value is `memory`.

register-domain
: The attribute value shall be an {ref}`SpecTypeInterfaceRegisterDomain`. If
  the value is present, then it shall be the address domain of the register
  block, otherwise the address domain is `device`.

register-prefix
: The attribute value shall be an optional string. If the value is present,
  then it will be used to prefix register bit field names, otherwise the value
  of the `name` attribute will be used.

registers
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterDefinition`.

(SpecTypeLicenseItemType)=

### License Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `license`. This set of attributes specifies a license which a
work may take. The tooling uses the item to present the license of a work. It
also uses the item to list the license of a foreign part. The following
explicit attributes are mandatory:

- `identifier`

- `name`

- `reproduce-text`

- `text`

- `uri`

The explicit attributes for this type are:

identifier
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the SPDX license identifier of the license.

name
: The attribute value shall be a string. It shall be the full name of the
  license.

reproduce-text
: The attribute value shall be a boolean. It shall be true, if a work under
  this license shall reproduce the license text, otherwise it shall be false. A
  work which reproduces no text states the identifier and the optional uri.

text
: The attribute value shall be an optional string. If the value is present,
  then it shall be the license text. The value shall be present, if
  reproduce-text is true.

uri
: The attribute value shall be an optional string. If the value is present,
  then it shall be the uniform resource identifier of the license.

(SpecTypeOrganizationItemType)=

### Organization Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `organization`. This set of attributes specifies an
organization. Items such as persons and references refer to the organization
item, so that its name is stated at one place. All explicit attributes shall be
specified. The explicit attributes for this type are:

name
: The attribute value shall be a string. It shall be the name of the
  organization.

(SpecTypePersonItemType)=

### Person Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `person`. This set of attributes specifies a person. Items such
as inspections, documents and references refer to the person item, so that the
data of the person is stated at one place. A change of the item, for example a
rectification or a pseudonymisation, reaches each document which the build
produces again. The item contains only the name, since the documents need
nothing more. The UID of the item shall not contain the name, so that a
pseudonymisation reaches each link to the item. Only the `name` attribute is
mandatory. The explicit attributes for this type are:

first-name
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the first names of the person, otherwise the person has only
  the name.

name
: The attribute value shall be a string. It shall be the last name of the
  person, a role, or a pseudonym. The documents refer to the person by the
  first names and this name.

(SpecTypeProxyItemType)=

### Proxy Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `proxy`. Items of similar characteristics may link to a proxy
item through links with the {ref}`SpecTypeProxyMemberLinkRole`. A proxy item
resolves to the first member item which is enabled. Proxies may be used to
provide an interface with a common name and implementations which depend on
configuration options. For example, in one configuration a constant could be a
compile time constant and in another configuration it could be a read-only
object.

(SpecTypeReference)=

### Reference

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `reference`. This set of attributes specifies a reference to
something with a title. The following explicit attributes are mandatory:

- `reference-type`

- `title`

- `work-hash`

- `work-url`

The explicit attributes for this type are:

date
: The attribute value shall be a {ref}`SpecTypeDate`. It shall be the date of
  the referenced work. A work identified by a commit needs a date, since a
  change of the version control system rewrites the commit.

others
: The attribute value shall be a boolean. If the attribute is present and its
  value is true, then the list of authors of the work shall end with "and
  others".

reference-type
: The attribute value shall be a string. It shall be the reference type.

title
: The attribute value shall be a string. It shall be the title of the work.

work-base-url
: The attribute value shall be a string. It shall be the base URL of the
  referenced work. A path of a reference location or of a reference link is
  relative to this URL.

work-hash
: The attribute value shall be an {ref}`SpecTypeOptionalSHA256Digest`. If the
  value is present, then it shall be the SHA256 hash value of the referenced
  work.

work-url
: The attribute value shall be an optional string. If the value is present,
  then it shall be the URL to the referenced work.

This type is refined by the following types:

- {ref}`SpecTypeArticleReference`

- {ref}`SpecTypeBookReference`

- {ref}`SpecTypeBookletReference`

- {ref}`SpecTypeConferenceProceedingsReference`

- {ref}`SpecTypeInBookReference`

- {ref}`SpecTypeInCollectionReference`

- {ref}`SpecTypeInConferenceProceedingsReference`

- {ref}`SpecTypeManualReference`

- {ref}`SpecTypeMastersOrPhDThesisReference`

- {ref}`SpecTypeMiscellaneousReference`

- {ref}`SpecTypeTechnicalReportReference`

(SpecTypeArticleReference)=

### Article Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `article`. This set of attributes specifies a
reference to an article. The following explicit attributes are mandatory:

- `journal`

- `year`

The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the article. The reference contributor links with the field
  `author` take precedence over the value.

doi
: The attribute value shall be a string. It shall be the digital object
  identifier (DOI) of the article.

journal
: The attribute value shall be a string. It shall be the name of the journal,
  magazine, report, or newspaper in which the article was published.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  journal, magazine, or report.

pages
: The attribute value shall be a string. It shall be the page numbers on which
  the article appears.

volume
: The attribute value shall be a string. It shall be the volume number of the
  journal.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeBookReference)=

### Book Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `book`. This set of attributes specifies a reference
to a book. Only the `year` attribute is mandatory. The explicit attributes for
this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the book. The reference contributor links with the field `author`
  take precedence over the value.

edition
: The attribute value shall be a string. It shall be the edition of the book.

editor
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the editor or the list of
  editors of the book. The reference contributor links with the field `editor`
  take precedence over the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  book.

publisher
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the name of the publisher. The reference contributor links
  with the field `publisher` take precedence over the value.

series
: The attribute value shall be a string. It shall be the series of books the
  book was published.

volume
: The attribute value shall be a string. It shall be the volume of a
  multi-volume book.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeBookletReference)=

### Booklet Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `booklet`. This set of attributes specifies a
reference to a booklet. None of the explicit attributes is mandatory, they are
all optional. The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the booklet. The reference contributor links with the field
  `author` take precedence over the value.

howpublished
: The attribute value shall be a string. It shall be the publishing method.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeConferenceProceedingsReference)=

### Conference Proceedings Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `proceedings`. This set of attributes specifies a
reference to the proceedings of a conference. Only the `year` attribute is
mandatory. The explicit attributes for this type are:

editor
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the editor or the list of
  editors of the conference proceedings. The reference contributor links with
  the field `editor` take precedence over the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  conference proceedings.

organization
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the associated organization. The reference contributor links
  with the field `organization` take precedence over the value.

publisher
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the name of the publisher. The reference contributor links
  with the field `publisher` take precedence over the value.

series
: The attribute value shall be a string. It shall be the series of the
  conference proceedings the article was published.

volume
: The attribute value shall be a string. It shall be the volume of the
  conference proceedings.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeInBookReference)=

### In Book Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `inbook`. This set of attributes specifies a
reference to a work in a book. The following explicit attributes are mandatory:

- `chapter`

- `pages`

- `year`

The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the book. The reference contributor links with the field `author`
  take precedence over the value.

chapter
: The attribute value shall be a string. It shall be the chapter number.

edition
: The attribute value shall be a string. It shall be the edition of the book.

editor
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the editor or the list of
  editors of the book. The reference contributor links with the field `editor`
  take precedence over the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  journal, magazine, or tech-report.

pages
: The attribute value shall be a string. It shall be the page numbers,
  separated either by commas or double-hyphens.

publication-type
: The attribute value shall be a string. If the attribute is present, it shall
  be the publication type overriding the default.

publisher
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the name of the publisher. The reference contributor links
  with the field `publisher` take precedence over the value.

series
: The attribute value shall be a string. It shall be the series of books the
  book was published.

volume
: The attribute value shall be a string. It shall be the volume of a
  multi-volume book.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeInCollectionReference)=

### In Collection Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `incollection`. This set of attributes specifies a
reference to a work in a book. The following explicit attributes are mandatory:

- `booktitle`

- `year`

The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the book. The reference contributor links with the field `author`
  take precedence over the value.

booktitle
: The attribute value shall be a string. It shall be the title of the book.

chapter
: The attribute value shall be a string. It shall be the chapter number.

edition
: The attribute value shall be a string. It shall be the edition of the book.

editor
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the editor or the list of
  editors of the book. The reference contributor links with the field `editor`
  take precedence over the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  journal, magazine, or tech-report.

pages
: The attribute value shall be a string. It shall be the page numbers,
  separated either by commas or double-hyphens.

publication-type
: The attribute value shall be a string. If the attribute is present, it shall
  be the publication type overriding the default.

publisher
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the name of the publisher. The reference contributor links
  with the field `publisher` take precedence over the value.

series
: The attribute value shall be a string. It shall be the series of books the
  book was published.

volume
: The attribute value shall be a string. It shall be the volume of a
  multi-volume book.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeInConferenceProceedingsReference)=

### In Conference Proceedings Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `inproceedings`. This set of attributes specifies a
reference to an article in a conference proceedings. The following explicit
attributes are mandatory:

- `booktitle`

- `year`

The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the article. The reference contributor links with the field
  `author` take precedence over the value.

booktitle
: The attribute value shall be a string. It shall be the title of the
  conference proceedings.

doi
: The attribute value shall be a string. It shall be the digital object
  identifier (DOI) of the article.

editor
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the editor or the list of
  editors of the article. The reference contributor links with the field
  `editor` take precedence over the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  conference proceedings.

organization
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the associated organization. The reference contributor links
  with the field `organization` take precedence over the value.

pages
: The attribute value shall be a string. It shall be the page numbers,
  separated either by commas or double-hyphens.

publisher
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the name of the publisher. The reference contributor links
  with the field `publisher` take precedence over the value.

series
: The attribute value shall be a string. It shall be the series of the
  conference proceedings the article was published.

volume
: The attribute value shall be a string. It shall be the volume of the
  conference proceedings.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeManualReference)=

### Manual Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `manual`. This set of attributes specifies a
reference to a manual. None of the explicit attributes is mandatory, they are
all optional. The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the manual. The reference contributor links with the field
  `author` take precedence over the value.

edition
: The attribute value shall be a string. It shall be the edition of the manual.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

organization
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the associated organization. The reference contributor links
  with the field `organization` take precedence over the value.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeMastersOrPhDThesisReference)=

### Masters or Ph.D. Thesis Reference

This type refines the following types:

- {ref}`SpecTypeReference` through the `reference-type` attribute if the value
  is `mastersthesis`

- {ref}`SpecTypeReference` through the `reference-type` attribute if the value
  is `phdthesis`

This set of attributes specifies a reference to a masters or Ph.D. thesis. Only
the `year` attribute is mandatory. The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the thesis. The reference contributor links with the field
  `author` take precedence over the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

publication-type
: The attribute value shall be a string. If the attribute is present, it shall
  be the publication type overriding the default.

school
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the school where the thesis was written. The reference
  contributor links with the field `school` take precedence over the value.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeMiscellaneousReference)=

### Miscellaneous Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `misc`. This set of attributes specifies a reference
to a work. None of the explicit attributes is mandatory, they are all optional.
The explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the work. The reference contributor links with the field `author`
  take precedence over the value.

howpublished
: The attribute value shall be a string. It shall be the publishing method.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeTechnicalReportReference)=

### Technical Report Reference

This type refines the {ref}`SpecTypeReference` through the `reference-type`
attribute if the value is `techreport`. This set of attributes specifies a
reference to a technical report. Only the `year` attribute is mandatory. The
explicit attributes for this type are:

author
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. If the
  attribute is present, then its value shall be the author or the list of
  authors of the technical report. The reference contributor links with the
  field `author` take precedence over the value.

institution
: The attribute value shall be a string. If the attribute is present, then its
  value shall be the institution that was involved in the publishing. The
  reference contributor links with the field `institution` take precedence over
  the value.

month
: The attribute value shall be a {ref}`SpecTypeMonth`. It shall be the month of
  publication.

note
: The attribute value shall be a string. It shall be associated miscellaneous
  information.

number
: The attribute value shall be a string. It shall be the issue number of the
  technical report.

publication-type
: The attribute value shall be a string. If the attribute is present, it shall
  be the publication type overriding the default.

year
: The attribute value shall be a string. It shall be the year of publication.

(SpecTypeReferenceLocation)=

### Reference Location

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `reference-location`. This set of attributes specifies an area
within a referenced work. The item shall have exactly one link with the
reference-location role to the referenced work. Items may link to a reference
location with the reference role. None of the explicit attributes is mandatory,
they are all optional. The explicit attributes for this type are:

anchor
: The attribute value shall be a string. It shall be the anchor of the area
  within the page of the referenced work. The anchor is the fragment of the URL
  without the number sign. An example is the identifier of a section heading.
  The anchor replaces the anchor which the label yields.

label
: The attribute value shall be a string. It shall be the label to the area
  within the referenced work. The label format is specific to the referenced
  work. An example is a label to a document location.

location
: The attribute value shall be a string. It shall be the location of the area
  within the referenced work. An example is a section number.

name
: The attribute value shall be a string. It shall be the name of the area
  within the referenced work. An example is the name of a chapter or a section.

path
: The attribute value shall be a string. It shall be the path to the component
  of the area within the referenced work. The path format is specific to the
  referenced work. An example is the path to a page or a part of resource
  locator.

(SpecTypeRequirementDispositionItemType)=

### Requirement Disposition Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `requirement-disposition`. This set of attributes provides the
disposition of a requirement which the software product does not satisfy. The
item shall have exactly one link to the requirement with the
{ref}`SpecTypeRequirementDispositionLinkRole`.

A specification states a requirement which the software product does not
satisfy. A rule of an external standard is the common case, and a hardware
erratum is another. A reviewer finds an omission by a scan of the requirements.
An omission which nobody wrote down stays invisible. Such a requirement needs
evidence like any other.

A {ref}`SpecTypeRequirementValidationItemType` item and a
{ref}`SpecTypeTestCaseItemType` item both state that the software product
satisfies the requirement. Neither states the disposition of a requirement
which it does not satisfy. A disposition is the third kind of evidence, and it
closes the branch of the specification tree as the other two do. A requirement
is therefore validated or dispositioned.

The requirement names the rule it comes from. It links the work which states
the rule with the reference role, and the location of that link gives the rule
within the work.

A requirement may carry a validation for one configuration and a disposition
for another. Each item states its configuration through the `enabled-by`
attribute. All explicit attributes shall be specified. The explicit attributes
for this type are:

disposition
: The attribute value shall be a {ref}`SpecTypeRequirementDispositionKind`. It
  shall be the disposition of the requirement.

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  state the reason for the disposition.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2026 embedded brains GmbH & Co. KG
disposition: not-met
enabled-by: true
links:
- role: requirement-disposition
  uid: ../req/urgent-mechanism
text: |
  The connection writes a zero urgent pointer and does not process the
  urgent flag of a received segment.  RFC 9293 advises new applications
  against the use of the urgent mechanism.
type: requirement-disposition
```

(SpecTypeRequirementItemType)=

### Requirement Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `requirement`. This set of attributes specifies a requirement.
The following explicit attributes are mandatory:

- `rationale`

- `requirement-type`

- `text`

The explicit attributes for this type are:

rationale
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall state the rationale or justification of
  the requirement.

references
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeExternalReference`.

requirement-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  requirement item type.

text
: The attribute value shall be a {ref}`SpecTypeRequirementText`. It shall state
  the requirement.

This type is refined by the following types:

- {ref}`SpecTypeFunctionalRequirementItemType`

- {ref}`SpecTypeNonFunctionalRequirementItemType`

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
enabled-by: true
functional-type: capability
links: []
rationale: |
  It keeps you busy.
requirement-type: functional
text: |
  The system shall do crazy things.
type: requirement
```

(SpecTypeFunctionalRequirementItemType)=

### Functional Requirement Item Type

This type refines the {ref}`SpecTypeRequirementItemType` through the
`requirement-type` attribute if the value is `functional`. This set of
attributes specifies a functional requirement. All explicit attributes shall be
specified. The explicit attributes for this type are:

functional-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  functional type of the requirement.

This type is refined by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeFatalErrorRequirementItemType`

- {ref}`SpecTypeGenericFunctionalRequirementItemType`

(SpecTypeActionRequirementItemType)=

### Action Requirement Item Type

This type refines the {ref}`SpecTypeFunctionalRequirementItemType` through the
`functional-type` attribute if the value is `action`. This set of attributes
specifies functional requirements and corresponding validation test code. The
functional requirements of an action are specified. An action performs a step
in a finite state machine. An action is implemented through a function or a
macro. The action is performed through a call of the function or an execution
of the code of a macro expansion by an actor. The actor is for example a task
or an interrupt service routine.

For action requirements which specify the function of an interface, there shall
be exactly one link with the {ref}`SpecTypeInterfaceFunctionLinkRole` to the
interface of the action.

The action requirements are specified by

- a list of pre-conditions, each with a set of states,

- a list of post-conditions, each with a set of states,

- the transition of pre-condition states to post-condition states through the
  action.

Along with the requirements, the test code to generate a validation test is
specified. For an action requirement it is verified that all variations of
pre-condition states have a set of post-condition states specified in the
transition map. All transitions are covered by the generated test code. The
following explicit attributes are mandatory:

- `post-conditions`

- `pre-conditions`

- `skip-reasons`

- `test-action`

- `test-brief`

- `test-cleanup`

- `test-context`

- `test-context-support`

- `test-description`

- `test-header`

- `test-includes`

- `test-local-includes`

- `test-prepare`

- `test-setup`

- `test-stop`

- `test-support`

- `test-target`

- `test-teardown`

- `transition-map`

The explicit attributes for this type are:

post-conditions
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementCondition`.

pre-conditions
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementCondition`.

representative-products
: The attribute value shall be a list. Each list element shall be a list. Each
  list element shall be an {ref}`SpecTypeActionRequirementName`. If the value
  is present, then it shall be the list of representative products. A
  representative product is a composite condition. Its representatives are the
  combinations of the representatives of the current states of its
  pre-conditions. A variant runs as many representative indices as its largest
  composite condition or state has. A composite condition or state with fewer
  representatives repeats its last one. A pre-condition shall be in at most one
  representative product.

skip-reasons
: The attribute value shall be an {ref}`SpecTypeActionRequirementSkipReasons`.

test-action
: The attribute value shall be a {ref}`SpecTypeCLanguageFunctionScopeFormat`.
  It shall be the test action code.

test-brief
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall be the test case brief description.

test-cleanup
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFunctionScopeFormat`. If the value is present,
  then it shall be the test cleanup code. The code is placed in the test action
  loop body after the test post-condition checks.

test-context
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeTestContextMember`.

test-context-support
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFileScopeFormat`. If the value is present,
  then it shall be the test context support code. The context support code is
  placed at file scope before the test context definition.

test-description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall be the test case description.

test-header
: The attribute value shall be a {ref}`SpecTypeTestHeader`.

test-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include <...>`.

test-local-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include "..."`.

test-prepare
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFunctionScopeFormat`. If the value is present,
  then it shall be the early test preparation code. The code is placed in the
  test action loop body before the test pre-condition preparations.

test-setup
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`.

test-stop
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`.

test-support
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFileScopeFormat`. If the value is present,
  then it shall be the test case support code. The support code is placed at
  file scope before the test case code.

test-target
: The attribute value shall be a string. It shall be the path to the generated
  test case source file.

test-teardown
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`.

transition-map
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementTransition`.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
enabled-by: true
functional-type: action
links: []
post-conditions:
- name: Status
  states:
  - name: Success
    test-code: |
      /* Check that the status is SUCCESS */
    text: |
      The status shall be SUCCESS.
  - name: Error
    test-code: |
      /* Check that the status is ERROR */
    text: |
      The status shall be ERROR.
  test-epilogue: null
  test-prologue: null
- name: Data
  states:
  - name: Unchanged
    test-code: |
      /* Check that the data is unchanged */
    text: |
      The data shall be unchanged by the action.
  - name: Red
    test-code: |
      /* Check that the data is red */
    text: |
      The data shall be red.
  - name: Green
    test-code: |
      /* Check that the data is green */
    text: |
      The data shall be green.
  test-epilogue: null
  test-prologue: null
pre-conditions:
- name: Data
  states:
  - name: NullPtr
    test-code: |
      /* Set data pointer to NULL */
    text: |
      The data pointer shall be NULL.
  - name: Valid
    test-code: |
      /* Set data pointer to reference a valid data buffer */
    text: |
      The data pointer shall reference a valid data buffer.
  test-epilogue: null
  test-prologue: null
- name: Option
  states:
  - name: Red
    test-code: |
      /* Set option to RED */
    text: |
      The option shall be RED.
  - name: Green
    test-code: |
      /* Set option to GREEN */
    text: |
      The option shall be GREEN.
  test-epilogue: null
  test-prologue: null
requirement-type: functional
skip-reasons: {}
test-action: |
  /* Call the function of the action */
test-brief: null
test-cleanup: null
test-context:
- brief: null
  description: null
  member: void *data
- brief: null
  description: null
  member: option_type option
test-context-support: null
test-description: null
test-header: null
test-includes: []
test-local-includes: []
test-prepare: null
test-setup: null
test-stop: null
test-support: null
test-target: tc-red-green-data.c
test-teardown: null
transition-map:
- enabled-by: true
  post-conditions:
    Status: Error
    Data: Unchanged
  pre-conditions:
    Data: NullPtr
    Option: all
- enabled-by: true
  post-conditions:
    Status: Success
    Data: Red
  pre-conditions:
    Data: Valid
    Option: Red
- enabled-by: true
  post-conditions:
    Status: Success
    Data: Green
  pre-conditions:
    Data: Valid
    Option: Green
rationale: null
text: |
  ${.:/text-template}
type: requirement
```

(SpecTypeFatalErrorRequirementItemType)=

### Fatal Error Requirement Item Type

This type refines the {ref}`SpecTypeFunctionalRequirementItemType` through the
`functional-type` attribute if the value is `fatal-error`. This set of
attributes specifies a fatal error. All explicit attributes shall be specified.
The explicit attributes for this type are:

test-brief
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the test suite brief description.

test-case-code
: The attribute value shall be a {ref}`SpecTypeCLanguageFunctionScopeFormat`.
  It shall be the test case code. The test case code is placed in a function
  which has two parameters. The `source` parameter contains the fatal source.
  The `code` parameter contains the fatal code.

test-description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the test suite description.

test-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include <...>`.

test-local-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include "..."`.

test-support
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFileScopeFormat`. If the value is present,
  then it shall be the test case support code. The support code is placed at
  file scope before the test case code.

test-target
: The attribute value shall be a string. It shall be the path to the generated
  target test suite source file.

(SpecTypeGenericFunctionalRequirementItemType)=

### Generic Functional Requirement Item Type

This type refines the following types:

- {ref}`SpecTypeFunctionalRequirementItemType` through the `functional-type`
  attribute if the value is `capability`

- {ref}`SpecTypeFunctionalRequirementItemType` through the `functional-type`
  attribute if the value is `dependability-function`

- {ref}`SpecTypeFunctionalRequirementItemType` through the `functional-type`
  attribute if the value is `function`

- {ref}`SpecTypeFunctionalRequirementItemType` through the `functional-type`
  attribute if the value is `interface-define-not-defined`

- {ref}`SpecTypeFunctionalRequirementItemType` through the `functional-type`
  attribute if the value is `operational`

- {ref}`SpecTypeFunctionalRequirementItemType` through the `functional-type`
  attribute if the value is `safety-function`

Items of this type state a functional requirement with the functional type
defined by the specification type refinement.

(SpecTypeNonFunctionalRequirementItemType)=

### Non-Functional Requirement Item Type

This type refines the {ref}`SpecTypeRequirementItemType` through the
`requirement-type` attribute if the value is `non-functional`. This set of
attributes specifies a non-functional requirement. All explicit attributes
shall be specified. The explicit attributes for this type are:

non-functional-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  non-functional type of the requirement.

This type is refined by the following types:

- {ref}`SpecTypeDesignGroupRequirementItemType`

- {ref}`SpecTypeDesignPropertyRequirementItemType`

- {ref}`SpecTypeDesignTargetItemType`

- {ref}`SpecTypeECSSAnnexItemType`

- {ref}`SpecTypeECSSRequirementItemType`

- {ref}`SpecTypeErrataGroupRequirementItemType`

- {ref}`SpecTypeGenericNonFunctionalRequirementItemType`

- {ref}`SpecTypeRuntimeMeasurementEnvironmentItemType`

- {ref}`SpecTypeRuntimePerformanceRequirementItemType`

- {ref}`SpecTypeStandardItemType`

(SpecTypeDesignGroupRequirementItemType)=

### Design Group Requirement Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `design-group`. This set of
attributes specifies a design group requirement. Design group requirements have
an explicit reference to the associated Doxygen group specified by the
`identifier` attribute. Design group requirements have an implicit validation
by inspection method. The qualification toolchain shall perform the inspection
and check that the specified Doxygen group exists in the software source code.
All explicit attributes shall be specified. The explicit attributes for this
type are:

identifier
: The attribute value shall be a
  {ref}`SpecTypeRequirementDesignGroupIdentifier`.

(SpecTypeDesignPropertyRequirementItemType)=

### Design Property Requirement Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `design-property`. This set
of attributes specifies a design property requirement. A design property states
a fact of the design which holds for a subset of the configurations, for
example the instruction set architecture. The `enabled-by` attribute of the
design property selects the configurations. An item which holds only under the
design property links to it through the design property role.

(SpecTypeDesignTargetItemType)=

### Design Target Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `design-target`. This set
of attributes specifies a design {term}`target`. Targets shall provide

- runtime performance limits through
  {ref}`SpecTypeRuntimePerformanceLimitsProviderLinkRole` links to
  {ref}`SpecTypeRuntimePerformanceLimitsProviderItemType` items,

- test timeouts through {ref}`SpecTypeTestTimeoutsLinkRole` links to
  {ref}`SpecTypeTestTimeoutsItemType` items, and

- test failure and code coverage gap verifications through
  {ref}`SpecTypeVerificationProviderLinkRole` links to
  {ref}`SpecTypeDesignTargetItemType`, {ref}`SpecTypeVerificationItemType`, or
  {ref}`SpecTypeVerificationGroup` items. All explicit attributes shall be
  specified. The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall briefly describe the target.

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall thoroughly describe the target.

key
: The attribute value shall be a string. It shall be the target key.

name
: The attribute value shall be a string. It shall be the target name.

target-hash
: The attribute value shall be a {ref}`SpecTypeStringOrStringList`. It shall be
  the target hash.

(SpecTypeECSSAnnexItemType)=

### ECSS Annex Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `ecss-annex`. An annex item
refines the standard item. The clauses of the annex refine the annex item.

This set of attributes specifies an annex of an {term}`ECSS` standard, such as
a document requirements definition. All explicit attributes shall be specified.
The explicit attributes for this type are:

annex
: The attribute value shall be a string. It shall be the letter of the annex.

name
: The attribute value shall be a string. It shall be the title of the annex
  without its letter, such as `Software system specification (SSS) - DRD`.

(SpecTypeECSSRequirementItemType)=

### ECSS Requirement Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `ecss`. This set of
attributes specifies an {term}`ECSS` requirement. The following explicit
attributes are mandatory:

- `aim`

- `bullet`

- `expected-output`

- `name`

- `notes`

- `section`

The explicit attributes for this type are:

aim
: The attribute value shall be an optional string. If the value is present, it
  shall be the aim.

annex-section
: The attribute value shall be a string. It shall be the section number within
  the annex, such as `4.1` in the clause `B.2.1<4.1>a`.

bullet
: The attribute value shall be a string. It shall be the requirement clause
  bullet.

ecss-type
: The attribute value shall be an {ref}`SpecTypeECSSClauseType`. It shall be
  the type of the clause. If the attribute is absent, the clause is a
  requirement.

expected-output
: The attribute value shall be an optional string. If the value is present, it
  shall be the expected output.

name
: The attribute value shall be a string. It shall be the requirement subject.

notes
: The attribute value shall be a list of strings. It shall be the list of
  notes.

section
: The attribute value shall be a string. It shall be the requirement section
  number. In an annex, it shall be the section number without the annex
  section, such as `B.2.1` in the clause `B.2.1<4.1>a`.

(SpecTypeErrataGroupRequirementItemType)=

### Errata Group Requirement Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `errata-group`. This set of
attributes specifies an errata group requirement. The item links to each errata
document which it answers for with the `reference` role. Each enabled erratum
of these documents needs a validation of the item which resolves the erratum.
The documents shall have at least one erratum each.

(SpecTypeGenericNonFunctionalRequirementItemType)=

### Generic Non-Functional Requirement Item Type

This type refines the following types:

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `build-configuration`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `constraint`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `design`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `documentation`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `interface`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `interface-requirement`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `maintainability`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `performance`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `portability`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `quality`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `reliability`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `resource`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `safety`

- {ref}`SpecTypeNonFunctionalRequirementItemType` through the
  `non-functional-type` attribute if the value is `sow`

Items of this type state a non-functional requirement with the non-functional
type defined by the specification type refinement.

(SpecTypeRuntimeMeasurementEnvironmentItemType)=

### Runtime Measurement Environment Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is
`performance-runtime-environment`. This set of attributes specifies a runtime
measurement environment. All explicit attributes shall be specified. The
explicit attributes for this type are:

name
: The attribute value shall be a string. It shall be the runtime measurement
  environment name. See also {ref}`SpecTypeRuntimeMeasurementEnvironmentName`.

(SpecTypeRuntimePerformanceRequirementItemType)=

### Runtime Performance Requirement Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `performance-runtime`. The
item shall have exactly one link with the
{ref}`SpecTypeRuntimeMeasurementRequestLinkRole`. A requirement text processor
shall support a substitution of `${.:/limit-kind}`:

- For a {ref}`SpecTypeRuntimeMeasurementValueKind` of `min-lower-bound` or
  `min-upper-bound`, the substitution of `${.:/limit-kind}` shall be
  `"minimum"`.

- For a {ref}`SpecTypeRuntimeMeasurementValueKind` of `mean-lower-bound` or
  `mean-upper-bound`, the substitution of `${.:/limit-kind}` shall be `"mean"`.

- For a {ref}`SpecTypeRuntimeMeasurementValueKind` of `max-lower-bound` or
  `max-upper-bound`, the substitution of `${.:/limit-kind}` shall be
  `"maximum"`.

A requirement text processor shall support a substitution of
`${.:/limit-condition}`:

- For a {ref}`SpecTypeRuntimeMeasurementValueKind` of `min-lower-bound`,
  `mean-lower-bound`, or `max-lower-bound`, the substitution of
  `${.:/limit-condition}` shall be `"greater than or equal to <value>"` with
  <value> being the value of the corresponding entry in the
  {ref}`SpecTypeRuntimeMeasurementValueTable`.

- For a {ref}`SpecTypeRuntimeMeasurementValueKind` of `min-upper-bound`,
  `mean-upper-bound`, or `max-upper-bound`, the substitution of
  `${.:/limit-condition}` shall be `"less than or equal to <value>"` with
  <value> being the value of the corresponding entry in the
  {ref}`SpecTypeRuntimeMeasurementValueTable`.

A requirement text processor shall support a substitution of
`${.:/environment}`. The value of the substitution shall be
`"<environment> environment"` with <environment> being the environment of the
corresponding entry in the {ref}`SpecTypeRuntimeMeasurementEnvironmentTable`.

This set of attributes specifies a runtime performance requirement. Along with
the requirement, the validation test code to execute a measure runtime request
is specified. All explicit attributes shall be specified. The explicit
attributes for this type are:

params
: The attribute value shall be a {ref}`SpecTypeRuntimePerformanceParameterSet`.

test-body
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. It shall
  provide the code of the measure runtime body handler. In contrast to other
  methods, this method is mandatory.

test-cleanup
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. It may
  provide the code to clean up the measure runtime request. This method is
  called before the cleanup method of the corresponding
  {ref}`SpecTypeRuntimeMeasurementTestItemType` item and after the request.

test-prepare
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. It may
  provide the code to prepare the measure runtime request. This method is
  called after the prepare method of the corresponding
  {ref}`SpecTypeRuntimeMeasurementTestItemType` item and before the request.

test-setup
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. It may
  provide the code of the measure runtime setup handler.

test-teardown
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. It may
  provide the code of the measure runtime teardown handler.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
enabled-by: true
links:
- role: runtime-measurement-request
  uid: ../val/perf
params: {}
rationale: null
test-body:
  brief: |
    Get a buffer.
  code: |
    ctx->status = rtems_partition_get_buffer( ctx->part_many, &ctx->buffer );
  description: null
test-cleanup: null
test-prepare: null
test-setup: null
test-teardown:
  brief: |
    Return the buffer.
  code: |
    rtems_status_code sc;

    T_quiet_rsc_success( ctx->status );

    sc = rtems_partition_return_buffer( ctx->part_many, ctx->buffer );
    T_quiet_rsc_success( sc );

    return tic == toc;
  description: null
text: |
  When a partition has exactly ${../val/perf:/params/buffer-count} free
  buffers, the ${.:/limit-kind} runtime of exactly
  ${../val/perf:/params/sample-count} successful calls to
  ${../if/get-buffer:/name} in the ${.:/environment} shall be
  ${.:/limit-condition}.
non-functional-type: performance-runtime
requirement-type: non-functional
type: requirement
```

(SpecTypeStandardItemType)=

### Standard Item Type

This type refines the {ref}`SpecTypeNonFunctionalRequirementItemType` through
the `non-functional-type` attribute if the value is `standard`. This set of
attributes specifies a standard. All explicit attributes shall be specified.
The explicit attributes for this type are:

name
: The attribute value shall be a string. It shall be the name of the standard.

(SpecTypeRequirementValidationItemType)=

### Requirement Validation Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `validation`. This set of attributes provides a requirement
validation evidence. The item shall have exactly one link to the validated
requirement with the {ref}`SpecTypeRequirementValidationLinkRole`. The
following explicit attributes are mandatory:

- `method`

- `text`

The explicit attributes for this type are:

method

: The attribute value shall be a {ref}`SpecTypeName`. It shall specify the
  requirement validation method (except validation by test). Validation by test
  is done through {ref}`SpecTypeTestCaseItemType` items.

references

: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeExternalReference`.

text

: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  provide the validation evidence depending on the validation method:

  - *By analysis*: A statement shall be provided how the requirement is met, by
    analysing static properties of the {term}`software product`.

  - *By inspection*: A statement shall be provided how the requirement is met,
    by inspection of the {term}`source code`.

  - *By review of design*: A rationale shall be provided to demonstrate how the
    requirement is satisfied implicitly by the software design.

This type is refined by the following types:

- {ref}`SpecTypeRequirementValidationMethod`

(SpecTypeRequirementValidationMethod)=

### Requirement Validation Method

This type refines the following types:

- {ref}`SpecTypeRequirementValidationItemType` through the `method` attribute
  if the value is `by-analysis`

- {ref}`SpecTypeRequirementValidationItemType` through the `method` attribute
  if the value is `by-inspection`

- {ref}`SpecTypeRequirementValidationItemType` through the `method` attribute
  if the value is `by-review-of-design`

(SpecTypeRuntimeMeasurementTestItemType)=

### Runtime Measurement Test Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `runtime-measurement-test`. This set of attributes specifies a
runtime measurement test case. All explicit attributes shall be specified. The
explicit attributes for this type are:

params
: The attribute value shall be a {ref}`SpecTypeRuntimeMeasurementParameterSet`.

test-brief
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall be the test case brief description.

test-cleanup
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. If the value
  is present, then it shall be the measure runtime request cleanup method. The
  method is called after each measure runtime request.

test-context
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeTestContextMember`.

test-context-support
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFileScopeFormat`. If the value is present,
  then it shall be the test context support code. The context support code is
  placed at file scope before the test context definition.

test-description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. If
  the value is present, then it shall be the test case description.

test-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include <...>`.

test-local-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include "..."`.

test-prepare
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. If the value
  is present, then it shall be the measure runtime request prepare method. The
  method is called before each measure runtime request.

test-setup
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. If the value
  is present, then it shall be the test case setup fixture method.

test-stop
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. If the value
  is present, then it shall be the test case stop fixture method.

test-support
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFileScopeFormat`. If the value is present,
  then it shall be the test case support code. The support code is placed at
  file scope before the test case code.

test-target
: The attribute value shall be a string. It shall be the path to the generated
  test case source file.

test-teardown
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`. If the value
  is present, then it shall be the test case teardown fixture method.

(SpecTypeRuntimePerformanceLimitsProviderItemType)=

### Runtime Performance Limits Provider Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `performance-runtime-limits-provider`. This set of attributes
specifies a set of runtime performance limits through
{ref}`SpecTypeRuntimePerformanceLimitsLinkRole` links to
{ref}`SpecTypeRuntimePerformanceRequirementItemType` items.

(SpecTypeSpecificationItemType)=

### Specification Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `spec`. This set of attributes specifies specification types.
All explicit attributes shall be specified. The explicit attributes for this
type are:

spec-description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the specification type.

spec-example
: The attribute value shall be an optional string. If the value is present,
  then it shall be an example of the specification type.

spec-info
: The attribute value shall be a {ref}`SpecTypeSpecificationInformation`.

spec-name
: The attribute value shall be an optional string. It shall be the human
  readable name of the specification type.

spec-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall the
  specification type.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2020 embedded brains GmbH & Co. KG
enabled-by: true
links:
- role: spec-member
  uid: root
- role: spec-refinement
  spec-key: type
  spec-value: example
  uid: root
spec-description: null
spec-example: null
spec-info:
  dict:
    attributes:
      an-example-attribute:
        description: |
          It shall be an example.
        spec-type: optional-str
      example-number:
        description: |
          It shall be the example number.
        spec-type: int
    description: |
      This set of attributes specifies an example.
    mandatory-attributes: all
spec-name: Example Item Type
spec-type: spec
type: spec
```

(SpecTypeStatementOfCompliance)=

### Statement of Compliance

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `statement-of-compliance`. This set of attributes provides a
statement of compliance. All explicit attributes shall be specified. The
explicit attributes for this type are:

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  provide the statement of compliance with respect to a requirement.

(SpecTypeTestCaseItemType)=

### Test Case Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `test-case`. This set of attributes specifies a test case. All
explicit attributes shall be specified. The explicit attributes for this type
are:

test-actions
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeTestCaseAction`.

test-brief
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the test case brief description.

test-context
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeTestContextMember`.

test-context-support
: The attribute value shall be an optional string. If the value is present,
  then it shall be the test context support code. The context support code is
  placed at file scope before the test context definition.

test-description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the test case description.

test-header
: The attribute value shall be a {ref}`SpecTypeTestHeader`.

test-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include <...>`.

test-local-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include "..."`.

test-setup
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`.

test-stop
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`.

test-support
: The attribute value shall be an optional string. If the value is present,
  then it shall be the test case support code. The support code is placed at
  file scope before the test case code.

test-target
: The attribute value shall be a string. It shall be the path to the generated
  target test case source file.

test-teardown
: The attribute value shall be a {ref}`SpecTypeTestSupportMethod`.

(SpecTypeTestConditionItemType)=

### Test Condition Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `test-condition`. This set of attributes specifies a condition
of one or more test cases. A test case links to the condition with the
`test-condition` role. The test plan presents the text in the section of each
linked test case which the `section` attribute names. A condition of the
section `procedure-constraint` may link to a test procedure with the
`test-condition-procedure` role. All explicit attributes shall be specified.
The explicit attributes for this type are:

section
: The attribute value shall be a {ref}`SpecTypeTestConditionSection`. It shall
  be the section of the test case specification which presents the text.

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  state the condition.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2026 embedded brains GmbH & Co. KG
enabled-by: true
links:
- role: test-condition-procedure
  uid: procedure
section: procedure-constraint
text: |
  The test case passes the gates of the test procedure before it runs on
  the device.
type: test-condition
```

(SpecTypeTestProcedureItemType)=

### Test Procedure Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `test-procedure`. This set of attributes specifies a test
procedure which a test runner description does not cover. The test plan
presents it in the test procedures chapter after the procedures of the test
runners. A test condition links to it with the `test-condition-procedure` role.
All explicit attributes shall be specified. The explicit attributes for this
type are:

name
: The attribute value shall be a string. It shall be the name of the test
  procedure.

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  describe the test procedure.

Please have a look at the following example:

```{code-block} yaml
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2026 embedded brains GmbH & Co. KG
enabled-by: true
links: []
name: Name of the test procedure
text: |
  The description of the test procedure.
type: test-procedure
```

(SpecTypeTestSuiteItemType)=

### Test Suite Item Type

This type refines the following types:

- {ref}`SpecTypeRootItemType` through the `type` attribute if the value is
  `memory-benchmark`

- {ref}`SpecTypeRootItemType` through the `type` attribute if the value is
  `test-suite`

This set of attributes specifies a test suite. All explicit attributes shall be
specified. The explicit attributes for this type are:

test-brief
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the test suite brief description.

test-code
: The attribute value shall be a {ref}`SpecTypeCLanguageFileScopeFormat`. It
  shall be the test suite code. The test suite code is placed at file scope in
  the target source file.

test-description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the test suite description.

test-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include <...>`.

test-local-includes
: The attribute value shall be a list of strings. It shall be a list of header
  files included via `#include "..."`.

test-target
: The attribute value shall be a string. It shall be the path to the generated
  target test suite source file.

(SpecTypeTestTimeoutsItemType)=

### Test Timeouts Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `test-timeouts`. This set of attributes specifies a set of test
timeouts. All explicit attributes shall be specified. The explicit attributes
for this type are:

time-of-last-update
: The attribute value shall be a string. It shall be the time of the last
  update in ISO 8601 format.

timeouts
: The attribute value shall be a
  {ref}`SpecTypeTestTimeoutsByBuildConfiguration`.

(SpecTypeToolConfigurationItemType)=

### Tool Configuration Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `tool-config`. This set of attributes specifies the
configuration of the tools. The file specitems.yml of a tree holds one such
item. A tool reads the item cache and performs every task of its own type. The
following explicit attributes are mandatory:

- `item-cache`

- `tasks`

The explicit attributes for this type are:

inline-items
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolInlineItem`. It shall be the items which the configuration
  adds to the item cache.

item-cache
: The attribute value shall be a {ref}`SpecTypeToolItemCache`. It shall be the
  item cache of the configuration.

tasks
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolTask`. It shall be the tasks of the configuration.

(SpecTypeVerificationGroup)=

### Verification Group

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `verification-group`. This set of attributes specifies a group
of verifications. The group members are the child items using
{ref}`SpecTypeVerificationMemberLinkRole` links.

(SpecTypeVerificationItemType)=

### Verification Item Type

This type refines the {ref}`SpecTypeRootItemType` through the `type` attribute
if the value is `verification`. This set of attributes specifies a
verification. The item shall have at least one link to the verified item with
the {ref}`SpecTypeVerificationLinkRole`. All explicit attributes shall be
specified. The explicit attributes for this type are:

text
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall
  state the verification.

verification-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  verification item type.

This type is refined by the following types:

- {ref}`SpecTypeCodeCoverageGapVerification`

- {ref}`SpecTypeTestFailureVerification`

(SpecTypeCodeCoverageGapVerification)=

### Code Coverage Gap Verification

This type refines the {ref}`SpecTypeVerificationItemType` through the
`verification-type` attribute if the value is `code-coverage-gap`. Only the
`areas` attribute is mandatory. The explicit attributes for this type are:

areas
: The attribute value shall be a {ref}`SpecTypeCodeCoverageScopeByName`. It
  shall be the description of applicable code areas.

may-be-covered
: The attribute value shall be a boolean. If the value is present and true,
  then a test run may cover the code areas, otherwise a test run does not cover
  the code areas.

(SpecTypeTestFailureVerification)=

### Test Failure Verification

This type refines the {ref}`SpecTypeVerificationItemType` through the
`verification-type` attribute if the value is `test-failure`. All explicit
attributes shall be specified. The explicit attributes for this type are:

acceptable-test-errors
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeAcceptableTestErrors`. It shall be the list of acceptable test
  errors.

(ReqEngSpecificationAttributeSetsAndValueTypes)=

## Specification Attribute Sets and Value Types

(SpecTypeAbsoluteUID)=

### Absolute UID

The value shall be a string. It shall be a valid absolute item UID. The value
shall match with the regular expression "`^/[a-zA-Z0-9._/-]*$`".

This type is used by the following types:

- {ref}`SpecTypeToolApplicationConfigurationTask`

- {ref}`SpecTypeToolInlineItem`

- {ref}`SpecTypeToolInterfaceDocumentationTask`

(SpecTypeAcceptableTestErrors)=

### Acceptable Test Errors

The value shall be a string. It specifies acceptable test errors. The value
shall be an element of

- "`no-begin-of-test-message`",

- "`no-end-of-test-message`",

- "`no-runtime-limits`",

- "`no-test-results`",

- "`unexpected-bsp`",

- "`unexpected-build`",

- "`unexpected-build-label`",

- "`unexpected-compiler`",

- "`unexpected-duration`",

- "`unexpected-failed-steps-count`",

- "`unexpected-report-hash`",

- "`unexpected-rtems-debug`",

- "`unexpected-rtems-multiprocessing`",

- "`unexpected-rtems-posix-api`",

- "`unexpected-rtems-profiling`",

- "`unexpected-rtems-smp`",

- "`unexpected-runtime-maximum`",

- "`unexpected-runtime-median`",

- "`unexpected-runtime-minimum`",

- "`unexpected-step-count`",

- "`unexpected-target-hash`",

- "`unexpected-tools`", and

- "`unexpected-version`".

This type is used by the following types:

- {ref}`SpecTypeTestFailureVerification`

(SpecTypeActionRequirementCondition)=

### Action Requirement Condition

This set of attributes defines an action pre-condition or post-condition. All
explicit attributes shall be specified. The explicit attributes for this type
are:

name
: The attribute value shall be an {ref}`SpecTypeActionRequirementName`.

states
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementState`.

test-epilogue
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFunctionScopeFormat`. If the value is present,
  then it shall be the test epilogue code. The epilogue code is placed in the
  test condition preparation or check before the state-specific code. The code
  may use a local variable `ctx` which points to the test context, see
  {ref}`SpecTypeTestContextMember`.

test-prologue
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFunctionScopeFormat`. If the value is present,
  then it shall be the test prologue code. The prologue code is placed in the
  test condition preparation or check after the state-specific code. The code
  may use a local variable `ctx` which points to the test context, see
  {ref}`SpecTypeTestContextMember`.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

(SpecTypeActionRequirementExpressionConditionSet)=

### Action Requirement Expression Condition Set

This set of attributes defines for the specified conditions a set of states.
Generic attributes may be specified. Each generic attribute key shall be an
{ref}`SpecTypeActionRequirementName`. Each generic attribute value shall be an
{ref}`SpecTypeActionRequirementExpressionStateSet`. There shall be at most one
generic attribute key for each condition. The key name shall be the condition
name. The value of each generic attribute shall be a set of states of the
condition.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`

(SpecTypeActionRequirementExpressionStateSet)=

### Action Requirement Expression State Set

A value of this type shall be of one of the following variants:

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementExpressionStateName`. The list defines a set
  of states of the condition.

- The value may be a string. It shall be the name of a state of the condition
  or `N/A` if the condition is not applicable. The value

  - shall match with the regular expression "`^[A-Z][a-zA-Z0-9]*$`",

  - or, shall be equal to "`N/A`".

This type is used by the following types:

- {ref}`SpecTypeActionRequirementExpressionConditionSet`

(SpecTypeActionRequirementName)=

### Action Requirement Name

The value shall be a string. It shall be the name of a condition or a state of
a condition used to define pre-conditions and post-conditions of an action
requirement. It shall be formatted in CamelCase. It should be brief and
abbreviated. The rationale for this is that the names are used in tables and
the horizontal space is limited by the page width. The more conditions you have
in an action requirement, the shorter the names should be. The name `NA` is
reserved and indicates that a condition is not applicable. The value

- shall match with the regular expression "`^[A-Z][a-zA-Z0-9]*$`",

- and, shall be not equal to "`NA`".

This type is used by the following types:

- {ref}`SpecTypeActionRequirementCondition`

- {ref}`SpecTypeActionRequirementExpressionConditionSet`

- {ref}`SpecTypeActionRequirementPreConditionStatesSkipDefinition`

- {ref}`SpecTypeActionRequirementRepresentative`

- {ref}`SpecTypeActionRequirementSkipReasons`

- {ref}`SpecTypeActionRequirementState`

- {ref}`SpecTypeActionRequirementTransitionPostConditions`

- {ref}`SpecTypeActionRequirementTransitionPreConditions`

(SpecTypeActionRequirementPreConditionStatesBooleanExpression)=

### Action Requirement Pre-Condition States Boolean Expression

A value of this type is a boolean expression.

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. The
    *and* operator evaluates to the *logical and* of the evaluation results of
    the expressions in the list.

  not
  : The attribute value shall be an
    {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. The
    *not* operator evaluates to the *logical not* of the evaluation results of
    the expression.

  or
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. The
    *or* operator evaluates to the *logical or* of the evaluation results of
    the expressions in the list.

  pre-conditions
  : The attribute value shall be an
    {ref}`SpecTypeActionRequirementExpressionConditionSet`. The
    *pre-conditions* operator evaluates to true, if the pre-condition states of
    the associated transition are contained in the specified pre-condition set,
    otherwise to false.

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. This
  list of expressions evaluates to the *logical or* of the evaluation results
  of the expressions in the list.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`

- {ref}`SpecTypeActionRequirementPreConditionStatesSkipDefinition`

- {ref}`SpecTypeActionRequirementTransitionPreConditionStateSet`

(SpecTypeActionRequirementPreConditionStatesSkipDefinition)=

### Action Requirement Pre-Condition States Skip Definition

This set of attributes defines the condition and reason why a transition shall
be skipped. All explicit attributes shall be specified. The explicit attributes
for this type are:

condition
: The attribute value shall be an
  {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. This
  expression defines if a transition shall be skipped.

reason
: The attribute value shall be an {ref}`SpecTypeActionRequirementName`. It
  shall be the name of a skip reason.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementTransitionPreConditionStateSet`

(SpecTypeActionRequirementRepresentative)=

### Action Requirement Representative

This set of attributes defines a representative of an action pre-condition
state. A representative is one value of the class of values which the state
stands for. All explicit attributes shall be specified. The explicit attributes
for this type are:

name
: The attribute value shall be an {ref}`SpecTypeActionRequirementName`. It
  shall be the name of the representative. The test log joins the name of the
  state and the name of the representative without a separator, for example
  `PositiveMax` for the representative `Max` of the state `Positive`. The
  joined name shall differ from each state name and each other joined name of
  the pre-condition.

test-code
: The attribute value shall be a {ref}`SpecTypeCLanguageFunctionScopeFormat`.
  It shall be the test code to prepare the representative. The code runs before
  the test code of the state. The code may use `${.:skip}` to skip the current
  run of the representative, if the representative is infeasible with a state
  of another pre-condition. The code may use a local variable `ctx` which
  points to the test context, see {ref}`SpecTypeTestContextMember`.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementState`

(SpecTypeActionRequirementSkipReasons)=

### Action Requirement Skip Reasons

This set of attributes specifies skip reasons used to justify why transitions
in the transition map are skipped. Generic attributes may be specified. Each
generic attribute key shall be an {ref}`SpecTypeActionRequirementName`. Each
generic attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. The key
defines the name of a skip reason. The name can be used in
{ref}`SpecTypeActionRequirementTransitionPostConditions` to skip the
corresponding transitions. The value shall give a reason why the transitions
are skipped.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

(SpecTypeActionRequirementState)=

### Action Requirement State

This set of attributes defines an action pre-condition or post-condition state.
The following explicit attributes are mandatory:

- `name`

- `test-code`

- `text`

The explicit attributes for this type are:

name
: The attribute value shall be an {ref}`SpecTypeActionRequirementName`.

representatives
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementRepresentative`. If the value is present, then
  it shall be the list of representatives of the pre-condition state. For each
  variant of the transition map, the generated test runs the action once for
  each representative index up to the largest representative count of the
  pre-condition states of the variant. A state with fewer representatives
  repeats its last representative. Each representative of a state therefore
  runs at least once in each variant which prepares the state, unless its code
  skips the run. The generated test checks that each representative of a state
  ran, if the state ran. A post-condition state shall have no representatives.

test-code
: The attribute value shall be an
  {ref}`SpecTypeOptionalCLanguageFunctionScopeFormat`. If the value is present,
  then it shall be the test code to prepare or check the state of the
  condition. For a state with representatives, the code runs after the code of
  the representative. The code may use a local variable `ctx` which points to
  the test context, see {ref}`SpecTypeTestContextMember`. If the value is null,
  then the state shall have representatives.

text
: The attribute value shall be a {ref}`SpecTypeRequirementText`. It shall
  define the state of the condition.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementCondition`

(SpecTypeActionRequirementTransition)=

### Action Requirement Transition

This set of attributes defines the transition from multiple sets of states of
pre-conditions to a set of states of post-conditions through an action in an
action requirement. The ability to specify multiple sets of states of
pre-conditions which result in a common set of post-conditions may allow a more
compact specification of the transition map. For example, let us suppose you
want to specify the action of a function with a pointer parameter. The function
performs an early check that the pointer is NULL and in this case returns an
error code. The pointer condition dominates the action outcome if the pointer
is NULL. Other pre-condition states can be simply set to `all` for this
transition. All explicit attributes shall be specified. The explicit attributes
for this type are:

enabled-by
: The attribute value shall be an {ref}`SpecTypeEnabledByExpression`. The
  transition map may be customized to support configuration variants through
  this attribute. The default transitions (`enabled-by: true`) shall be
  specified before the customized variants in the list.

post-conditions
: The attribute value shall be an
  {ref}`SpecTypeActionRequirementTransitionPostConditions`.

pre-conditions
: The attribute value shall be an
  {ref}`SpecTypeActionRequirementTransitionPreConditions`.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

(SpecTypeActionRequirementTransitionPostConditionState)=

### Action Requirement Transition Post-Condition State

A value of this type shall be of one of the following variants:

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementExpression`. The list contains expressions to
  define the state of the corresponding post-condition.

- The value may be a string. It shall be the name of a state of the
  corresponding post-condition or `N/A` if the post-condition is not
  applicable. The value

  - shall match with the regular expression "`^[A-Z][a-zA-Z0-9]*$`",

  - or, shall be equal to "`N/A`".

This type is used by the following types:

- {ref}`SpecTypeActionRequirementTransitionPostConditions`

(SpecTypeActionRequirementTransitionPostConditions)=

### Action Requirement Transition Post-Conditions

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes defines for each
  post-condition the state after the action for a transition in an action
  requirement. Generic attributes may be specified. Each generic attribute key
  shall be an {ref}`SpecTypeActionRequirementName`. Each generic attribute
  value shall be an
  {ref}`SpecTypeActionRequirementTransitionPostConditionState`. There shall be
  exactly one generic attribute key for each post-condition. The key name shall
  be the post-condition name. The value of each generic attribute shall be the
  state of the post-condition or `N/A` if the post-condition is not applicable.

- The value may be a string. It shall be the name of a skip reason. If a skip
  reason is given instead of a listing of post-condition states, then this
  transition is skipped and no test code runs for this transition. The value

  - shall match with the regular expression "`^[A-Z][a-zA-Z0-9]*$`",

  - and, shall be not equal to "`NA`".

This type is used by the following types:

- {ref}`SpecTypeActionRequirementTransition`

(SpecTypeActionRequirementTransitionPreConditionStateSet)=

### Action Requirement Transition Pre-Condition State Set

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes represents all
  states of the pre-condition in the transition descriptor through
  pre-condition state expressions. If none of the expressions evaluate to true,
  then the state is defined as not applicable in the transition. None of the
  explicit attributes is mandatory, they are all optional. The explicit
  attributes for this type are:

  applicable
  : The attribute value shall be an
    {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. If the
    state is not already defined as not applicable by the `not-applicable`
    attribute, then the expression defines if a pre-condition state is
    applicable for a transition. If the expression evaluates to true, then the
    state is applicable.

  not-applicable
  : The attribute value shall be an
    {ref}`SpecTypeActionRequirementPreConditionStatesBooleanExpression`. This
    expression defines if a pre-condition state is not applicable for a
    transition. If the expression evaluates to true, then the state is not
    applicable.

  skip
  : The attribute value shall be an
    {ref}`SpecTypeActionRequirementPreConditionStatesSkipDefinition`. This
    attribute defines if a transition shall be skipped.

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeActionRequirementName`. The list defines the set of states of
  the pre-condition in the transition.

- The value may be a string. The value `all` represents all states of the
  pre-condition in the transition descriptor. The value `N/A` marks the
  pre-condition as not applicable in the transition descriptor. The value shall
  be an element of

  - "`all`", and

  - "`N/A`".

This type is used by the following types:

- {ref}`SpecTypeActionRequirementTransitionPreConditions`

(SpecTypeActionRequirementTransitionPreConditions)=

### Action Requirement Transition Pre-Conditions

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes defines for each
  pre-condition the set of states before the action for a transition in an
  action requirement. Generic attributes may be specified. Each generic
  attribute key shall be an {ref}`SpecTypeActionRequirementName`. Each generic
  attribute value shall be an
  {ref}`SpecTypeActionRequirementTransitionPreConditionStateSet`. There shall
  be exactly one generic attribute key for each pre-condition. The key name
  shall be the pre-condition name. The value of each generic attribute shall be
  a set of states of the pre-condition.

- The value may be a string. If this name is specified instead of explicit
  pre-condition states, then the post-condition states of this entry are used
  to define all remaining transitions of the map. The value shall be equal to
  "`default`".

This type is used by the following types:

- {ref}`SpecTypeActionRequirementTransition`

(SpecTypeAffiliationLinkRole)=

### Affiliation Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `affiliation`. This set of attributes specifies the affiliation role
of links. A person item links to the organization items of which the person is
a member. A work refers to the affiliations which are valid at the date or the
year of the work. A work without a date and a year refers to the affiliations
without an end. None of the explicit attributes is mandatory, they are all
optional. The explicit attributes for this type are:

from
: The attribute value shall be a {ref}`SpecTypeDate`. If the attribute is
  present, then its value shall be the first date of the affiliation, otherwise
  the affiliation has no start.

until
: The attribute value shall be a {ref}`SpecTypeDate`. If the attribute is
  present, then its value shall be the last date of the affiliation, otherwise
  the affiliation lasts.

(SpecTypeApplicationConfigurationOptionName)=

### Application Configuration Option Name

The value shall be a string. It shall be the name of an application
configuration option. The value shall match with the regular expression
"`^(CONFIGURE_|BSP_)[A-Z0-9_]+$`".

This type is used by the following types:

- {ref}`SpecTypeApplicationConfigurationOptionItemType`

(SpecTypeBooleanOrIntegerOrString)=

### Boolean or Integer or String

A value of this type shall be of one of the following variants:

- The value may be a boolean.

- The value may be an integer number.

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeInterfaceReturnValue`

(SpecTypeBuildActionBooleanOrIntegerOrString)=

### Build Action Boolean or Integer or String

A value of this type shall be of one of the following variants:

- The value may be a boolean.

- The value may be an integer number.

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

(SpecTypeBuildActionInteger)=

### Build Action Integer

The value shall be an integer number.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

(SpecTypeBuildActionIntegerOrString)=

### Build Action Integer or String

A value of this type shall be of one of the following variants:

- The value may be an integer number.

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

(SpecTypeBuildAssemblerOption)=

### Build Assembler Option

The value shall be a string. It shall be an option for the assembler. The
options are used to assemble the sources of this item. The options defined by
this attribute succeed the options presented to the item by the build item
context.

This type is used by the following types:

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildStartFileItemType`

(SpecTypeBuildCCompilerOption)=

### Build C Compiler Option

The value shall be a string. It shall be an option for the C compiler. The
options are used to compile the sources of this item. The options defined by
this attribute succeed the options presented to the item by the build item
context.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildBSPItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildObjectsItemType`

- {ref}`SpecTypeBuildOptionCCompilerCheckAction`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildCPreprocessorOption)=

### Build C Preprocessor Option

The value shall be a string. It shall be an option for the C preprocessor. The
options are used to preprocess the sources of this item. The options defined by
this attribute succeed the options presented to the item by the build item
context.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildBSPItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildObjectsItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildStartFileItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildCXXCompilerOption)=

### Build C++ Compiler Option

The value shall be a string. It shall be an option for the C++ compiler. The
options are used to compile the sources of this item. The options defined by
this attribute succeed the options presented to the item by the build item
context.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildObjectsItemType`

- {ref}`SpecTypeBuildOptionCXXCompilerCheckAction`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildDependencyLinkRole)=

### Build Dependency Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `build-dependency`. It defines the build dependency role of links.

(SpecTypeBuildEnabledByExpression)=

### Build Enabled-By Expression

A value of this type shall be an expression which defines under which
conditions the specification item or parts of it are enabled. The expression is
evaluated with the use of an *enabled set*. This is a set of strings which
indicate enabled features.

A value of this type shall be of one of the following variants:

- The value may be a boolean. This expression evaluates directly to the boolean
  value.

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeBuildEnabledByExpression`. The *and* operator evaluates to
    the *logical and* of the evaluation results of the expressions in the list.

  eq
  : The attribute value shall be a list of strings. The *eq* operator evaluates
    a list of strings with at least one element. If all strings are equal, then
    the evaluation result is true, otherwise false.

  is-directory
  : The attribute value shall be a string. If the value is a path from the top
    source directory to a directory, this expression evaluates to true,
    otherwise to false.

  is-file
  : The attribute value shall be a string. If the value is a path from the top
    source directory to a file, this expression evaluates to true, otherwise to
    false.

  not
  : The attribute value shall be a {ref}`SpecTypeBuildEnabledByExpression`. The
    *not* operator evaluates to the *logical not* of the evaluation results of
    the expression.

  or
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeBuildEnabledByExpression`. The *or* operator evaluates to the
    *logical or* of the evaluation results of the expressions in the list.

- The value may be a list. Each list element shall be a
  {ref}`SpecTypeBuildEnabledByExpression`. This list of expressions evaluates
  to the *logical or* of the evaluation results of the expressions in the list.

- The value may be a string. If the value is in the *enabled set*, this
  expression evaluates to true, otherwise to false.

This type is used by the following types:

- {ref}`SpecTypeBuildEnabledByExpression`

- {ref}`SpecTypeBuildOptionDefaultValue`

- {ref}`SpecTypeBuildRule`

Please have a look at the following example:

```{code-block} yaml
enabled-by:
  and:
  - SOME_FEATURE
  - not: ANOTHER_FEATURE
  - is-directory: path/to/directory
  - is-file: path/to/file
```

(SpecTypeBuildIncludePath)=

### Build Include Path

The value shall be a string. It shall be a path to header files. The path is
used by the C preprocessor to search for header files. It succeeds the includes
presented to the item by the build item context. For an
{ref}`SpecTypeBuildGroupItemType` item the includes are visible to all items
referenced by the group item. For {ref}`SpecTypeBuildBSPItemType`,
{ref}`SpecTypeBuildObjectsItemType`, {ref}`SpecTypeBuildLibraryItemType`,
{ref}`SpecTypeBuildStartFileItemType`, and
{ref}`SpecTypeBuildTestProgramItemType` items the includes are only visible to
the sources specified by the item itself and they do not propagate to
referenced items.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildBSPItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildObjectsItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildStartFileItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildInstallDirective)=

### Build Install Directive

This set of attributes specifies files installed by a build item. The following
explicit attributes are mandatory:

- `destination`

- `source`

The explicit attributes for this type are:

destination
: The attribute value shall be a string. It shall be the install destination
  directory.

glob
: The attribute value shall be a string. If the attribute is present, it shall
  be the Python glob pattern defining the source files installed in the
  destination directory. The pattern shall be relative to the base source
  directory specified by the `source` attribute. The relative path is preserved
  in the installation destination.

source
: The attribute value shall be a {ref}`SpecTypeBuildInstallationSource`. If the
  `glob` attribute is present, then it shall be the source base directory used
  to glob the source files for installation in the destination directory,
  otherwise it shall be the list of source files to be installed in the
  destination directory. The path to the base source directory or a source file
  shall be relative to the directory of the {file}`wscript`.

This type is used by the following types:

- {ref}`SpecTypeBuildBSPItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildObjectsItemType`

(SpecTypeBuildInstallPath)=

### Build Install Path

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be the installation path of a
  {ref}`SpecTypeBuildTarget`.

This type is used by the following types:

- {ref}`SpecTypeBuildConfigurationFileItemType`

- {ref}`SpecTypeBuildConfigurationHeaderItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildStartFileItemType`

(SpecTypeBuildInstallationSource)=

### Build Installation Source

A value of this type shall be of one of the following variants:

- The value may be a list. Each list element shall be a string.

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeBuildInstallDirective`

(SpecTypeBuildLinkStaticLibraryDirective)=

### Build Link Static Library Directive

The value shall be a string. It shall be an external static library identifier.
The library is used to link programs referenced by this item, e.g. `m` for
`libm.a`. The library is added to the build command through the `stlib`
attribute. It shall not be used for internal static libraries. Internal static
libraries shall be specified through the `use-after` and `use-before`
attributes to enable a proper build dependency tracking.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildLinkerOption)=

### Build Linker Option

The value shall be a string. It shall be an option for the linker. The options
are used to link executables. The options defined by this attribute succeed the
options presented to the item by the build item context.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildOptionAction)=

### Build Option Action

This set of attributes specifies a build option action. Exactly one of the
explicit attributes shall be specified. The explicit attributes for this type
are:

append-test-cppflags
: The attribute value shall be a string. It shall be the name of a test
  program. The action appends the action value to the `CPPFLAGS` of the test
  program. The name shall correspond to the name of a
  {ref}`SpecTypeBuildTestProgramItemType` item. Due to the processing order of
  items, there is no way to check if the name specified by the attribute value
  is valid.

assert-aligned
: The attribute value shall be a {ref}`SpecTypeBuildActionInteger`. The action
  asserts that the action value is aligned according to the attribute value.

assert-eq
: The attribute value shall be a
  {ref}`SpecTypeBuildActionBooleanOrIntegerOrString`. The action asserts that
  the action value is equal to the attribute value.

assert-ge
: The attribute value shall be a {ref}`SpecTypeBuildActionIntegerOrString`. The
  action asserts that the action value is greater than or equal to the
  attribute value.

assert-gt
: The attribute value shall be a {ref}`SpecTypeBuildActionIntegerOrString`. The
  action asserts that the action value is greater than the attribute value.

assert-in-set
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildActionIntegerOrString`. The action asserts that the action
  value is in the attribute value set.

assert-int16
: The attribute shall have no value. The action asserts that the action value
  is a valid signed 16-bit integer.

assert-int32
: The attribute shall have no value. The action asserts that the action value
  is a valid signed 32-bit integer.

assert-int64
: The attribute shall have no value. The action asserts that the action value
  is a valid signed 64-bit integer.

assert-int8
: The attribute shall have no value. The action asserts that the action value
  is a valid signed 8-bit integer.

assert-le
: The attribute value shall be a {ref}`SpecTypeBuildActionIntegerOrString`. The
  action asserts that the action value is less than or equal to the attribute
  value.

assert-lt
: The attribute value shall be a {ref}`SpecTypeBuildActionIntegerOrString`. The
  action asserts that the action value is less than the attribute value.

assert-ne
: The attribute value shall be a
  {ref}`SpecTypeBuildActionBooleanOrIntegerOrString`. The action asserts that
  the action value is not equal to the attribute value.

assert-power-of-two
: The attribute shall have no value. The action asserts that the action value
  is a power of two.

assert-uint16
: The attribute shall have no value. The action asserts that the action value
  is a valid unsigned 16-bit integer.

assert-uint32
: The attribute shall have no value. The action asserts that the action value
  is a valid unsigned 32-bit integer.

assert-uint64
: The attribute shall have no value. The action asserts that the action value
  is a valid unsigned 64-bit integer.

assert-uint8
: The attribute shall have no value. The action asserts that the action value
  is a valid unsigned 8-bit integer.

check-cc
: The attribute value shall be a
  {ref}`SpecTypeBuildOptionCCompilerCheckAction`.

check-cxx
: The attribute value shall be a
  {ref}`SpecTypeBuildOptionCXXCompilerCheckAction`.

comment
: The attribute value shall be a string. There is no action performed. The
  attribute value is a comment.

define
: The attribute value shall be an optional string. The action adds a define to
  the configuration set. If the attribute value is present, then it is used as
  the name of the define, otherwise the `name` of the item is used. The value
  of the define is the action value. If the action value is a string, then it
  is quoted.

define-condition
: The attribute value shall be an optional string. The action adds a
  conditional define to the configuration set. If the attribute value is
  present, then it is used as the name of the define, otherwise the `name` of
  the item is used. The value of the define is the action value.

define-unquoted
: The attribute value shall be an optional string. The action adds a define to
  the configuration set. If the attribute value is present, then it is used as
  the name of the define, otherwise the `name` of the item is used. The value
  of the define is the action value. If the action value is a string, then it
  is not quoted.

env-append
: The attribute value shall be an optional string. The action appends the
  action value to an environment of the configuration set. If the attribute
  value is present, then it is used as the name of the environment variable,
  otherwise the `name` of the item is used.

env-assign
: The attribute value shall be an optional string. The action assigns the
  action value to an environment of the configuration set. If the attribute
  value is present, then it is used as the name of the environment variable,
  otherwise the `name` of the item is used.

env-enable
: The attribute value shall be an optional string. If the action value is true,
  then a name is appended to the `ENABLE` environment variable of the
  configuration set. If the attribute value is present, then it is used as the
  name, otherwise the `name` of the item is used.

find-program
: The attribute shall have no value. The action tries to find the program
  specified by the action value. Uses the `${PATH}` to find the program.
  Returns the result of the find operation, e.g. a path to the program.

find-tool
: The attribute shall have no value. The action tries to find the tool
  specified by the action value. Uses the tool paths specified by the
  `--rtems-tools` command line option. Returns the result of the find
  operation, e.g. a path to the program.

format-and-define
: The attribute value shall be an optional string. The action adds a define to
  the configuration set. If the attribute value is present, then it is used as
  the name of the define, otherwise the `name` of the item is used. The value
  of the define is the action value. The value is formatted according to the
  `format` attribute value.

get-boolean
: The attribute shall have no value. The action gets the action value for
  subsequent actions from a configuration file variable named by the items
  `name` attribute. If no such variable exists in the configuration file, then
  the default value is used. The value is converted to a boolean.

get-env
: The attribute value shall be a string. The action gets the action value for
  subsequent actions from the environment variable of the configuration set
  named by the attribute value.

get-integer
: The attribute shall have no value. The action gets the action value for
  subsequent actions from a configuration file variable named by the items
  `name` attribute. If no such variable exists in the configuration file, then
  the default value is used. The value is converted to an integer.

get-string
: The attribute shall have no value. The action gets the action value for
  subsequent actions from a configuration file variable named by the items
  `name` attribute. If no such variable exists in the configuration file, then
  the default value is used. The value is converted to a string.

get-string-command-line
: The attribute value shall be a string. The action gets the action value for
  subsequent actions from the value of a command line option named by the items
  `name` attribute. If no such command line option is present, then the
  attribute value is used. The value is converted to a string.

run
: The attribute value shall be a list of strings. The action executes the
  action value as a subprocess command.

script
: The attribute value shall be a string. The action executes the attribute
  value with the Python `eval()` function in the context of the script action
  handler.

set-test-state
: The attribute value shall be a {ref}`SpecTypeBuildOptionSetTestStateAction`.

set-value
: The attribute value shall be a {ref}`SpecTypeBuildOptionValue`. The action
  sets the action value for subsequent actions to the attribute value.

set-value-enabled-by
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildOptionDefaultValue`. The action sets the action value for
  subsequent actions to the first enabled attribute value.

split
: The attribute shall have no value. The action splits the action value.

substitute
: The attribute shall have no value. The action performs a `${VARIABLE}`
  substitution on the action value. Use `$$` for a plain `$` character.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionItemType`

(SpecTypeBuildOptionCCompilerCheckAction)=

### Build Option C Compiler Check Action

This set of attributes specifies a check done using the C compiler. All
explicit attributes shall be specified. The explicit attributes for this type
are:

cflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCCompilerOption`.

fragment
: The attribute value shall be a string. It shall be a code fragment used to
  check the availability of a certain feature through compilation with the C
  compiler. The resulting object is not linked to an executable.

message
: The attribute value shall be a string. It shall be a description of the
  feature to check.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

(SpecTypeBuildOptionCXXCompilerCheckAction)=

### Build Option C++ Compiler Check Action

This set of attributes specifies a check done using the C++ compiler. All
explicit attributes shall be specified. The explicit attributes for this type
are:

cxxflags
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeBuildCXXCompilerOption`.

fragment
: The attribute value shall be a string. It shall be a code fragment used to
  check the availability of a certain feature through compilation with the C++
  compiler. The resulting object is not linked to an executable.

message
: The attribute value shall be a string. It shall be a description of the
  feature to check.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

(SpecTypeBuildOptionDefaultValue)=

### Build Option Default Value

This set of attributes specifies a build option default value. All explicit
attributes shall be specified. The explicit attributes for this type are:

enabled-by
: The attribute value shall be a {ref}`SpecTypeBuildEnabledByExpression`.

value
: The attribute value shall be a {ref}`SpecTypeBuildOptionValue`. Its value
  shall be the default value for the associated enabled-by expression.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

- {ref}`SpecTypeBuildOptionItemType`

(SpecTypeBuildOptionName)=

### Build Option Name

The value shall be a string. It shall be the name of the build option. The
value shall match with the regular expression "`^[a-zA-Z_][a-zA-Z0-9_()]*$`".

This type is used by the following types:

- {ref}`SpecTypeBuildOptionItemType`

(SpecTypeBuildOptionSetTestStateAction)=

### Build Option Set Test State Action

This set of attributes specifies the test state for a set of test programs with
an optional reason. All explicit attributes shall be specified. The explicit
attributes for this type are:

reason
: The attribute value shall be an optional string. If the value is present,
  then it shall be the reason for the test state definition.

state
: The attribute value shall be a {ref}`SpecTypeBuildTestState`. It shall be the
  test state for the associated list of tests.

tests
: The attribute value shall be a list of strings. It shall be the list of test
  program names associated with the test state. The names shall correspond to
  the name of a {ref}`SpecTypeBuildTestProgramItemType` or
  {ref}`SpecTypeBuildAdaTestProgramItemType` item. Due to the processing order
  of items, there is no way to check if a specified test program name is valid.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

(SpecTypeBuildOptionValue)=

### Build Option Value

A value of this type shall be of one of the following variants:

- The value may be a boolean.

- The value may be an integer number.

- The value may be a list. Each list element shall be a string.

- There may be no value (null).

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeBuildOptionAction`

- {ref}`SpecTypeBuildOptionDefaultValue`

(SpecTypeBuildRule)=

### Build Rule

This set of attributes specifies a build rule. The consumer of the rule defines
the meaning of the attributes other than `enabled-by`. Only the `enabled-by`
attribute is mandatory. The explicit attributes for this type are:

enabled-by
: The attribute value shall be a {ref}`SpecTypeBuildEnabledByExpression`. The
  rule applies if this expression evaluates to true.

In addition to the explicit attributes, generic attributes may be specified.
Each generic attribute key shall be a {ref}`SpecTypeName`. The attribute value
may have any type.

This type is used by the following types:

- {ref}`SpecTypeBuildRules`

(SpecTypeBuildRules)=

### Build Rules

This set of attributes maps a key to a list of build rules. The key names the
consumer of the rules. Generic attributes may be specified. Each generic
attribute key shall be a {ref}`SpecTypeName`. Each generic attribute value
shall be a list. Each list element shall be a {ref}`SpecTypeBuildRule`.

This type is used by the following types:

- {ref}`SpecTypeBuildExtensionItemType`

(SpecTypeBuildSource)=

### Build Source

The value shall be a string. It shall be a source file. The path to a source
file shall be relative to the directory of the {file}`wscript`.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildBSPItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildObjectsItemType`

- {ref}`SpecTypeBuildStartFileItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildTarget)=

### Build Target

The value shall be a string. It shall be the target file path. The path to the
target file shall be relative to the directory of the {file}`wscript`. The
target file is located in the build tree.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildConfigurationFileItemType`

- {ref}`SpecTypeBuildConfigurationHeaderItemType`

- {ref}`SpecTypeBuildLibraryItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildStartFileItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildTestState)=

### Build Test State

The value shall be a string. This string defines a test state. The value shall
be an element of

- "`benchmark`",

- "`exclude`",

- "`expected-fail`",

- "`indeterminate`", and

- "`user-input`".

This type is used by the following types:

- {ref}`SpecTypeBuildOptionSetTestStateAction`

(SpecTypeBuildUseAfterDirective)=

### Build Use After Directive

The value shall be a string. It shall be an internal static library identifier.
The library is used to link programs referenced by this item, e.g. `z` for
`libz.a`. The library is placed after the use items of the build item context.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeBuildUseBeforeDirective)=

### Build Use Before Directive

The value shall be a string. It shall be an internal static library identifier.
The library is used to link programs referenced by this item, e.g. `z` for
`libz.a`. The library is placed before the use items of the build item context.

This type is used by the following types:

- {ref}`SpecTypeBuildAdaTestProgramItemType`

- {ref}`SpecTypeBuildGroupItemType`

- {ref}`SpecTypeBuildScriptItemType`

- {ref}`SpecTypeBuildTestProgramItemType`

(SpecTypeCLanguageDeclarationFormat)=

### C Language Declaration Format

The value shall be a string. The text shall be a C language declaration on a
single line. A parameter declaration, a compound member declaration and a bare
macro parameter name are such a declaration.

This type is used by the following types:

- {ref}`SpecTypeInterfaceCompoundMemberDeclaration`

- {ref}`SpecTypeInterfaceFunctionOrMacroDefinition`

(SpecTypeCLanguageFileScopeFormat)=

### C Language File Scope Format

The value shall be a string. The text shall be C language source code at file
scope.

This type is used by the following types:

- {ref}`SpecTypeTestSuiteItemType`

(SpecTypeCLanguageFunctionScopeFormat)=

### C Language Function Scope Format

The value shall be a string. The text shall be C language source code at
function scope.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeActionRequirementRepresentative`

- {ref}`SpecTypeFatalErrorRequirementItemType`

- {ref}`SpecTypeTestCaseAction`

- {ref}`SpecTypeTestCaseCheck`

- {ref}`SpecTypeTestSupportMethod`

(SpecTypeCitationGroupMemberLinkRole)=

### Citation Group Member Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `citation-group-member`. This set of attributes specifies a citation
group membership role of links. The link target is either a
{ref}`SpecTypeCitationGroupItemType` item or an item which hosts several
citation groups distinguished by their key. A group citation lists citations
for all group members. Citation groups may reference a specific area of the
target documents identified by the optional `label` and `path` attributes. The
area may be named through the optional `name` attribute. None of the explicit
attributes is mandatory, they are all optional. The explicit attributes for
this type are:

citation-group-key
: The attribute value shall be a string. It shall be the key of the citation
  group. The key selects a group of an item which hosts several citation
  groups. A link to a {ref}`SpecTypeCitationGroupItemType` item shall not have
  a key.

kind
: The attribute value shall be a string. It shall be the kind of the cited
  area. The kind format is specific to the user of the citation group. An
  example is the role of a document section in a traceability chain. The
  `member-kinds` attribute of a {ref}`SpecTypeCitationGroupItemType` item
  restricts the kinds of its members.

label
: The attribute value shall be a string. It shall be the label to the cited
  area. The label format is specific to the cited target. An example is a label
  to a document location.

name
: The attribute value shall be a string. It shall be the name of the cited
  area. The name format is specific to the cited target. An example is the name
  of a chapter or a section.

path
: The attribute value shall be a string. It shall be the path to the component
  of the cited area. The path format is specific to the cited target. An
  example is the path to a page or a part of resource locator.

(SpecTypeCitationGroupUserLinkRole)=

### Citation Group User Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `citation-group-user`. This set of attributes specifies a citation
group user role of links. The link source relies on the areas cited by the
members of the citation group. The link states the same as a link with the
{ref}`SpecTypeReferenceLinkRole` to each member area. The user of the citation
group defines the meaning of the `kind` attribute of the members. None of the
explicit attributes is mandatory, they are all optional. The explicit
attributes for this type are:

citation-group-key
: The attribute value shall be a string. It shall be the key of the citation
  group. The key selects a group of an item which hosts several citation
  groups. A link to a {ref}`SpecTypeCitationGroupItemType` item shall not have
  a key.

(SpecTypeCodeCoverageBranches)=

### Code Coverage Branches

For a code coverage gap verification, this set of attributes specifies
applicable branches of a file. All explicit attributes shall be specified. The
explicit attributes for this type are:

branches
: The attribute value shall be a list. Each list element shall be an integer
  number. It shall be the list of applicable branches. Branch numbers start
  with the number zero. Since GCC 14, the JSON gcov output is used by gcovr
  coverage aggregation and reporting tool. In this case, branches are
  identified by a `source_block_id` and `destination_block_id` pair. The
  `source_block_id` is the same for all branches of a line. In GCC 13 or
  earlier, a `branchno` is used to identify branches. This means that the
  branch identification depends on the target GCC version.

line
: The attribute value shall be an integer number. It shall be the source code
  line number of the branches. Line numbers start with the number one.

md5
: The attribute value shall be a {ref}`SpecTypeMD5HexDigest`. It shall be the
  MD5 digest of the source code line.

This type is used by the following types:

- {ref}`SpecTypeCodeCoverageFile`

(SpecTypeCodeCoverageFile)=

### Code Coverage File

For a code coverage gap verification, this set of attributes specifies the
applicable branches, function names, and lines of a file. All explicit
attributes shall be specified. The explicit attributes for this type are:

branches
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeCodeCoverageBranches`. It shall be the list of applicable
  branches.

functions
: The attribute value shall be a list of strings. It shall be the list of
  applicable function names.

lines
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeCodeCoverageLine`. It shall be the list of applicable line
  numbers.

This type is used by the following types:

- {ref}`SpecTypeCodeCoverageFileByScope`

(SpecTypeCodeCoverageFileByScope)=

### Code Coverage File by Scope

For a code coverage gap verification, this set of attributes specifies for each
code coverage scope the applicable file areas. Generic attributes may be
specified. Each generic attribute key shall be a string. Each generic attribute
value shall be a {ref}`SpecTypeCodeCoverageFile`.

This type is used by the following types:

- {ref}`SpecTypeCodeCoverageScopeByName`

(SpecTypeCodeCoverageLine)=

### Code Coverage Line

For a code coverage gap verification, this set of attributes specifies an
applicable line of a file. All explicit attributes shall be specified. The
explicit attributes for this type are:

line
: The attribute value shall be an integer number. It shall be the source code
  line number. Line numbers start with the number one.

md5
: The attribute value shall be a {ref}`SpecTypeMD5HexDigest`. It shall be the
  MD5 digest of the source code line.

This type is used by the following types:

- {ref}`SpecTypeCodeCoverageFile`

(SpecTypeCodeCoverageScopeByName)=

### Code Coverage Scope by Name

For a code coverage gap verification, this set of attributes specifies for each
name the applicable code coverage scope. Generic attributes may be specified.
Each generic attribute key shall be a string. Each generic attribute value
shall be a {ref}`SpecTypeCodeCoverageFileByScope`.

This type is used by the following types:

- {ref}`SpecTypeCodeCoverageGapVerification`

(SpecTypeConstraintEnforcement)=

### Constraint Enforcement

The value shall be a string. It specifies how a violation of the constraint is
detected. A constraint is an obligation on the user of the software product.
The software cannot guarantee the obligation. It can only report a violation.

The value `compile-time` states that the violation fails the build of the
software product. The value `run-time` states that the software product as
delivered detects the violation while it runs. The value `verification-build`
states that a detection mechanism exists. A build configuration for
verification carries the mechanism. The delivered software product does not
carry it. The value `none` states that no mechanism detects the violation.

A mechanism which only a verification build carries protects no user of the
delivery. Therefore the value `verification-build` differs from the value
`run-time`.

An absent attribute states nothing. The value `none` states that the author
examined the question and found the violation undetectable. The value shall be
an element of

- "`compile-time`",

- "`none`",

- "`run-time`", and

- "`verification-build`".

This type is used by the following types:

- {ref}`SpecTypeConstraintItemType`

(SpecTypeConstraintLinkRole)=

### Constraint Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `constraint`. It defines the constraint role of links. The link target
shall be a constraint.

(SpecTypeCopyright)=

### Copyright

The value shall be a string. It shall be a copyright statement of a copyright
holder of the specification item. The value

- shall match with the regular expression
  "`^\s*Copyright\s+\(C\)\s+[0-9]+,\s*[0-9]+\s+.+\s*$`",

- or, shall match with the regular expression
  "`^\s*Copyright\s+\(C\)\s+[0-9]+\s*-\s*[0-9]+\s+.+\s*$`",

- or, shall match with the regular expression
  "`^\s*Copyright\s+\(C\)\s+[0-9]+\s+.+\s*$`".

This type is used by the following types:

- {ref}`SpecTypeRootItemType`

(SpecTypeDate)=

### Date

The value shall be a string. It shall be a date in the ISO 8601 format. A
capital T separates an optional time from the date. A Z or an offset such as
`+08:00` gives the time zone of the time. The value shall match with the
regular expression
"`^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])(T([01][0-9]|2[0-3]):([0-5][0-9]):([0-5][0-9])(Z|(\+|-)([01][0-9]|2[0-3]):([0-5][0-9]))?)?\Z`".

This type is used by the following types:

- {ref}`SpecTypeAffiliationLinkRole`

- {ref}`SpecTypeReference`

(SpecTypeDesignPropertyLinkRole)=

### Design Property Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `design-property`. It defines the design property role of links. The
link source shall be an item which holds only under the design property. The
link target shall be a design property requirement. An item with at least one
link of this role is enabled only if at least one of the link targets is
enabled.

(SpecTypeECSSClauseType)=

### ECSS Clause Type

The value shall be a string. It specifies the type of an {term}`ECSS` clause.
The value shall be an element of

- "`permission`",

- "`recommendation`", and

- "`requirement`".

This type is used by the following types:

- {ref}`SpecTypeECSSRequirementItemType`

(SpecTypeEnabledByExpression)=

### Enabled-By Expression

A value of this type shall be an expression which defines under which
conditions the specification item or parts of it are enabled. The expression is
evaluated with the use of an *enabled set*. This is a set of strings which
indicate enabled features.

A value of this type shall be of one of the following variants:

- The value may be a boolean. This expression evaluates directly to the boolean
  value.

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeEnabledByExpression`. The *and* operator evaluates to the
    *logical and* of the evaluation results of the expressions in the list.

  eq
  : The attribute value shall be a list of strings. The *eq* operator evaluates
    a list of strings with at least one element. If all strings are equal, then
    the evaluation result is true, otherwise false.

  not
  : The attribute value shall be an {ref}`SpecTypeEnabledByExpression`. The
    *not* operator evaluates to the *logical not* of the evaluation results of
    the expression.

  or
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeEnabledByExpression`. The *or* operator evaluates to the
    *logical or* of the evaluation results of the expressions in the list.

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeEnabledByExpression`. This list of expressions evaluates to the
  *logical or* of the evaluation results of the expressions in the list.

- The value may be a string. If the value is in the *enabled set*, this
  expression evaluates to true, otherwise to false.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementTransition`

- {ref}`SpecTypeEnabledByExpression`

- {ref}`SpecTypeInterfaceEnumEnumerator`

- {ref}`SpecTypeInterfaceIncludeLinkRole`

- {ref}`SpecTypeRootItemType`

Please have a look at the following example:

```{code-block} yaml
enabled-by:
  and:
  - SOME_FEATURE
  - not: ANOTHER_FEATURE
```

(SpecTypeErrataResolutionLinkRole)=

### Errata Resolution Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `errata-resolution`. It defines the errata resolution role of links.
The link source shall be a validation of an errata group which states the
resolution of an erratum. The link target shall be an errata item of a document
which the errata group references.

(SpecTypeExternalDocumentReference)=

### External Document Reference

This type refines the {ref}`SpecTypeExternalReference` through the `type`
attribute if the value is `document`. It specifies a reference to a document.

All explicit attributes shall be specified. The explicit attributes for this
type are:

name
: The attribute value shall be a string. It shall be the name of the document.

(SpecTypeExternalFileReference)=

### External File Reference

This type refines the {ref}`SpecTypeExternalReference` through the `type`
attribute if the value is `file`. It specifies a reference to a file.

All explicit attributes shall be specified. The explicit attributes for this
type are:

hash
: The attribute value shall be a {ref}`SpecTypeSHA256Digest`. It shall be the
  SHA256 hash value of the content of the referenced file.

(SpecTypeExternalReference)=

### External Reference

This set of attributes specifies a reference to some object external to the
specification. All explicit attributes shall be specified. The explicit
attributes for this type are:

identifier
: The attribute value shall be a string. It shall be the type-specific
  identifier of the referenced object. For *group* references use the Doxygen
  group identifier. For *file* references use a file system path to the file.

type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the type of
  the referenced object.

This type is refined by the following types:

- {ref}`SpecTypeExternalDocumentReference`

- {ref}`SpecTypeExternalFileReference`

- {ref}`SpecTypeGenericExternalReference`

This type is used by the following types:

- {ref}`SpecTypeInterfaceUnspecifiedHeaderFileItemType`

- {ref}`SpecTypeInterfaceUnspecifiedItemType`

- {ref}`SpecTypeRequirementItemType`

- {ref}`SpecTypeRequirementValidationItemType`

(SpecTypeFloatingPointAssert)=

### Floating-Point Assert

A value of this type shall be an expression which asserts that the
floating-point value of the specified attribute satisfies the required
constraints.

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeFloatingPointAssert`. The *and* operator evaluates to the
    *logical and* of the evaluation results of the expressions in the list.

  eq
  : The attribute value shall be a floating-point number. The *eq* operator
    evaluates to true, if the value to check is equal to the value of this
    attribute, otherwise to false.

  ge
  : The attribute value shall be a floating-point number. The *ge* operator
    evaluates to true, if the value to check is greater than or equal to the
    value of this attribute, otherwise to false.

  gt
  : The attribute value shall be a floating-point number. The *gt* operator
    evaluates to true, if the value to check is greater than the value of this
    attribute, otherwise to false.

  le
  : The attribute value shall be a floating-point number. The *le* operator
    evaluates to true, if the value to check is less than or equal to the value
    of this attribute, otherwise to false.

  lt
  : The attribute value shall be a floating-point number. The *lt* operator
    evaluates to true, if the value to check is less than the value of this
    attribute, otherwise to false.

  ne
  : The attribute value shall be a floating-point number. The *ne* operator
    evaluates to true, if the value to check is not equal to the value of this
    attribute, otherwise to false.

  not
  : The attribute value shall be a {ref}`SpecTypeFloatingPointAssert`. The
    *not* operator evaluates to the *logical not* of the evaluation results of
    the expression.

  or
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeFloatingPointAssert`. The *or* operator evaluates to the
    *logical or* of the evaluation results of the expressions in the list.

- The value may be a list. Each list element shall be a
  {ref}`SpecTypeFloatingPointAssert`. This list of expressions evaluates to the
  *logical or* of the evaluation results of the expressions in the list.

This type is used by the following types:

- {ref}`SpecTypeFloatingPointAssert`

- {ref}`SpecTypeSpecificationFloatingPointValue`

(SpecTypeFunctionImplementationLinkRole)=

### Function Implementation Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `function-implementation`. It defines the function implementation role
of links. It is used to indicate that a
{ref}`SpecTypeFunctionalRequirementItemType` item specifies parts of the
function.

(SpecTypeGenericExternalReference)=

### Generic External Reference

This type refines the following types:

- {ref}`SpecTypeExternalReference` through the `type` attribute if the value is
  `define`

- {ref}`SpecTypeExternalReference` through the `type` attribute if the value is
  `function`

- {ref}`SpecTypeExternalReference` through the `type` attribute if the value is
  `group`

- {ref}`SpecTypeExternalReference` through the `type` attribute if the value is
  `macro`

- {ref}`SpecTypeExternalReference` through the `type` attribute if the value is
  `url`

- {ref}`SpecTypeExternalReference` through the `type` attribute if the value is
  `variable`

It specifies a reference to an object of the specified type.

(SpecTypeGlossaryLinkRole)=

### Glossary Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `glossary`. Items may link to a glossary group using this role.

(SpecTypeGlossaryMembershipLinkRole)=

### Glossary Membership Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `glossary-member`. It defines the glossary membership role of links.

(SpecTypeGlossaryRefinementLinkRole)=

### Glossary Refinement Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `glossary-refinement`. It defines the glossary refinement role of
links.

(SpecTypeIntegerAssert)=

### Integer Assert

A value of this type shall be an expression which asserts that the integer
value of the specified attribute satisfies the required constraints.

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeIntegerAssert`. The *and* operator evaluates to the *logical
    and* of the evaluation results of the expressions in the list.

  eq
  : The attribute value shall be an integer number. The *eq* operator evaluates
    to true, if the value to check is equal to the value of this attribute,
    otherwise to false.

  ge
  : The attribute value shall be an integer number. The *ge* operator evaluates
    to true, if the value to check is greater than or equal to the value of
    this attribute, otherwise to false.

  gt
  : The attribute value shall be an integer number. The *gt* operator evaluates
    to true, if the value to check is greater than the value of this attribute,
    otherwise to false.

  le
  : The attribute value shall be an integer number. The *le* operator evaluates
    to true, if the value to check is less than or equal to the value of this
    attribute, otherwise to false.

  lt
  : The attribute value shall be an integer number. The *lt* operator evaluates
    to true, if the value to check is less than the value of this attribute,
    otherwise to false.

  ne
  : The attribute value shall be an integer number. The *ne* operator evaluates
    to true, if the value to check is not equal to the value of this attribute,
    otherwise to false.

  not
  : The attribute value shall be an {ref}`SpecTypeIntegerAssert`. The *not*
    operator evaluates to the *logical not* of the evaluation results of the
    expression.

  or
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeIntegerAssert`. The *or* operator evaluates to the *logical
    or* of the evaluation results of the expressions in the list.

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeIntegerAssert`. This list of expressions evaluates to the
  *logical or* of the evaluation results of the expressions in the list.

This type is used by the following types:

- {ref}`SpecTypeIntegerAssert`

- {ref}`SpecTypeSpecificationIntegerValue`

(SpecTypeIntegerOrString)=

### Integer or String

A value of this type shall be of one of the following variants:

- The value may be an integer number.

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeApplicationConfigurationValueOptionItemType`

- {ref}`SpecTypeInterfaceEnumEnumerator`

(SpecTypeInterfaceBriefDescription)=

### Interface Brief Description

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be the brief description of the
  interface. It should be a single sentence. The value shall not match with the
  regular expression "`\n\n`".

This type is used by the following types:

- {ref}`SpecTypeApplicationConfigurationGroupItemType`

- {ref}`SpecTypeInterfaceCompoundItemType`

- {ref}`SpecTypeInterfaceCompoundMemberDefinition`

- {ref}`SpecTypeInterfaceDefineItemType`

- {ref}`SpecTypeInterfaceEnumItemType`

- {ref}`SpecTypeInterfaceEnumeratorItemType`

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

- {ref}`SpecTypeInterfaceGroupItemType`

- {ref}`SpecTypeInterfaceHeaderFileItemType`

- {ref}`SpecTypeInterfaceTypedefItemType`

- {ref}`SpecTypeInterfaceVariableItemType`

- {ref}`SpecTypeRegisterBitsDefinition`

- {ref}`SpecTypeRegisterBlockItemType`

- {ref}`SpecTypeRegisterDefinition`

(SpecTypeInterfaceCompoundDefinitionKind)=

### Interface Compound Definition Kind

The value shall be a string. It specifies how the interface compound is
defined. It may be a typedef only, the struct or union only, or a typedef with
a struct or union definition. The value shall be an element of

- "`struct-only`",

- "`typedef-and-struct`",

- "`typedef-and-union`",

- "`typedef-only`", and

- "`union-only`".

This type is used by the following types:

- {ref}`SpecTypeInterfaceCompoundItemType`

(SpecTypeInterfaceCompoundMemberCompound)=

### Interface Compound Member Compound

This type refines the following types:

- {ref}`SpecTypeInterfaceCompoundMemberDefinition` through the `kind` attribute
  if the value is `struct`

- {ref}`SpecTypeInterfaceCompoundMemberDefinition` through the `kind` attribute
  if the value is `union`

This set of attributes specifies an interface compound member compound. All
explicit attributes shall be specified. The explicit attributes for this type
are:

definition
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceCompoundMemberDefinitionDirective`.

(SpecTypeInterfaceCompoundMemberDeclaration)=

### Interface Compound Member Declaration

This type refines the {ref}`SpecTypeInterfaceCompoundMemberDefinition` through
the `kind` attribute if the value is `member`. This set of attributes specifies
an interface compound member declaration. All explicit attributes shall be
specified. The explicit attributes for this type are:

definition
: The attribute value shall be a {ref}`SpecTypeCLanguageDeclarationFormat`. It
  shall be the interface compound member declaration. On the declaration a
  context-sensitive substitution of item variables is performed.

(SpecTypeInterfaceCompoundMemberDefinition)=

### Interface Compound Member Definition

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes specifies an
  interface compound member definition. All explicit attributes shall be
  specified. The explicit attributes for this type are:

  brief
  : The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

  description
  : The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

  kind
  : The attribute value shall be a string. It shall be the interface compound
    member kind.

  name
  : The attribute value shall be a string. It shall be the interface compound
    member name.

- There may be no value (null).

This type is refined by the following types:

- {ref}`SpecTypeInterfaceCompoundMemberCompound`

- {ref}`SpecTypeInterfaceCompoundMemberDeclaration`

This type is used by the following types:

- {ref}`SpecTypeInterfaceCompoundMemberDefinitionDirective`

- {ref}`SpecTypeInterfaceCompoundMemberDefinitionVariant`

(SpecTypeInterfaceCompoundMemberDefinitionDirective)=

### Interface Compound Member Definition Directive

This set of attributes specifies an interface compound member definition
directive. All explicit attributes shall be specified. The explicit attributes
for this type are:

default
: The attribute value shall be an
  {ref}`SpecTypeInterfaceCompoundMemberDefinition`. The default definition will
  be used if no variant-specific definition is enabled.

variants
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceCompoundMemberDefinitionVariant`.

This type is used by the following types:

- {ref}`SpecTypeInterfaceCompoundItemType`

- {ref}`SpecTypeInterfaceCompoundMemberCompound`

(SpecTypeInterfaceCompoundMemberDefinitionVariant)=

### Interface Compound Member Definition Variant

This set of attributes specifies an interface compound member definition
variant. All explicit attributes shall be specified. The explicit attributes
for this type are:

definition
: The attribute value shall be an
  {ref}`SpecTypeInterfaceCompoundMemberDefinition`. The definition will be used
  if the expression defined by the `enabled-by` attribute evaluates to true. In
  generated header files, the expression is evaluated by the C preprocessor.

enabled-by
: The attribute value shall be an {ref}`SpecTypeInterfaceEnabledByExpression`.

This type is used by the following types:

- {ref}`SpecTypeInterfaceCompoundMemberDefinitionDirective`

(SpecTypeInterfaceDefinition)=

### Interface Definition

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be the definition. On the definition a
  context-sensitive substitution of item variables is performed.

This type is used by the following types:

- {ref}`SpecTypeInterfaceDefinitionDirective`

- {ref}`SpecTypeInterfaceDefinitionVariant`

(SpecTypeInterfaceDefinitionDirective)=

### Interface Definition Directive

This set of attributes specifies an interface definition directive. All
explicit attributes shall be specified. The explicit attributes for this type
are:

default
: The attribute value shall be an {ref}`SpecTypeInterfaceDefinition`. The
  default definition will be used if no variant-specific definition is enabled.

variants
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceDefinitionVariant`.

This type is used by the following types:

- {ref}`SpecTypeInterfaceDefineItemType`

- {ref}`SpecTypeInterfaceEnumeratorItemType`

- {ref}`SpecTypeInterfaceTypedefItemType`

- {ref}`SpecTypeInterfaceVariableItemType`

(SpecTypeInterfaceDefinitionVariant)=

### Interface Definition Variant

This set of attributes specifies an interface definition variant. All explicit
attributes shall be specified. The explicit attributes for this type are:

definition
: The attribute value shall be an {ref}`SpecTypeInterfaceDefinition`. The
  definition will be used if the expression defined by the `enabled-by`
  attribute evaluates to true. In generated header files, the expression is
  evaluated by the C preprocessor.

enabled-by
: The attribute value shall be an {ref}`SpecTypeInterfaceEnabledByExpression`.

This type is used by the following types:

- {ref}`SpecTypeInterfaceDefinitionDirective`

(SpecTypeInterfaceDescription)=

### Interface Description

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be the description of the interface. The
  description should be short and concentrate on the average case. All special
  cases, usage notes, constraints, error conditions, configuration
  dependencies, references, etc. should be described in the
  {ref}`SpecTypeInterfaceNotes`.

This type is used by the following types:

- {ref}`SpecTypeApplicationConfigurationOptionItemType`

- {ref}`SpecTypeInterfaceCompoundItemType`

- {ref}`SpecTypeInterfaceCompoundMemberDefinition`

- {ref}`SpecTypeInterfaceDefineItemType`

- {ref}`SpecTypeInterfaceEnumItemType`

- {ref}`SpecTypeInterfaceEnumeratorItemType`

- {ref}`SpecTypeInterfaceErrorNumberLinkRole`

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

- {ref}`SpecTypeInterfaceGroupItemType`

- {ref}`SpecTypeInterfaceHeaderFileItemType`

- {ref}`SpecTypeInterfaceParameter`

- {ref}`SpecTypeInterfaceReturnDirective`

- {ref}`SpecTypeInterfaceReturnValue`

- {ref}`SpecTypeInterfaceTypedefItemType`

- {ref}`SpecTypeInterfaceVariableItemType`

- {ref}`SpecTypeRegisterBitsDefinition`

- {ref}`SpecTypeRegisterBlockItemType`

- {ref}`SpecTypeRegisterDefinition`

(SpecTypeInterfaceEnabledByExpression)=

### Interface Enabled-By Expression

A value of this type shall be an expression which defines under which
conditions an interface definition is enabled. In generated header files, the
expression is evaluated by the C preprocessor.

A value of this type shall be of one of the following variants:

- The value may be a boolean. It is converted to 0 or 1. It defines a symbol in
  the expression.

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeInterfaceEnabledByExpression`. The *and* operator defines a
    *logical and* of the expressions in the list.

  not
  : The attribute value shall be an
    {ref}`SpecTypeInterfaceEnabledByExpression`. The *not* operator defines a
    *logical not* of the expression.

  or
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeInterfaceEnabledByExpression`. The *or* operator defines a
    *logical or* of the expressions in the list.

- The value may be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceEnabledByExpression`. It defines a *logical or* of the
  expressions in the list.

- The value may be a string. It defines a symbol in the expression.

This type is used by the following types:

- {ref}`SpecTypeInterfaceCompoundMemberDefinitionVariant`

- {ref}`SpecTypeInterfaceDefinitionVariant`

- {ref}`SpecTypeInterfaceEnabledByExpression`

- {ref}`SpecTypeInterfaceFunctionOrMacroDefinitionVariant`

- {ref}`SpecTypeRegisterBitsDefinitionVariant`

- {ref}`SpecTypeRegisterBlockMemberDefinitionVariant`

(SpecTypeInterfaceEnumDefinitionKind)=

### Interface Enum Definition Kind

The value shall be a string. It specifies how the enum is defined. It may be a
typedef only, the enum only, or a typedef with an enum definition. The value
shall be an element of

- "`enum-only`",

- "`typedef-and-enum`", and

- "`typedef-only`".

This type is used by the following types:

- {ref}`SpecTypeInterfaceEnumItemType`

(SpecTypeInterfaceEnumEnumerator)=

### Interface Enum Enumerator

This set of attributes specifies an enumerator inside the item of its enum. A
substitution refers to the name of an enumerator through the index of the
enumerator in the list, for example `${enum:/enumerators[3]/name}`. Only the
`name` attribute is mandatory. The explicit attributes for this type are:

comment
: The attribute value shall be a string. It shall be a comment. The header file
  places it before the enumerator. A blank line precedes the comment, except
  before the first enumerator of the enum.

enabled-by
: The attribute value shall be an {ref}`SpecTypeEnabledByExpression`. It shall
  define under which conditions the enum contains the enumerator. The enabled
  set of the item cache evaluates the expression, as it evaluates the
  enabled-by attribute of an enumerator item. The header file contains no
  preprocessor condition for the enumerator.

name
: The attribute value shall be a string. It shall be the name of the
  enumerator.

value
: The attribute value shall be an {ref}`SpecTypeIntegerOrString`. It shall be
  the value of the enumerator. Without it, the enumerator has no explicit
  value.

This type is used by the following types:

- {ref}`SpecTypeInterfaceEnumItemType`

(SpecTypeInterfaceEnumeratorLinkRole)=

### Interface Enumerator Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-enumerator`. It defines the interface enumerator role of
links.

(SpecTypeInterfaceErrorNumberLinkRole)=

### Interface Error Number Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `errno`. It defines the interface error number role of links.
{ref}`SpecTypeInterfaceFunctionOrMacroItemType` items may reference `errno`
constants used to indicate erroneous results with a description. All explicit
attributes shall be specified. The explicit attributes for this type are:

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`. It shall
  be the description of the erroneous result.

(SpecTypeInterfaceFunctionBody)=

### Interface Function Body

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. If the value is present, then it shall be the
  definition of a static inline function. On the function definition a
  context-sensitive substitution of item variables is performed. If no value is
  present, then the function is declared as an external function. The formatter
  skips the body of a macro. A macro body has no fixed grammar, so the
  clang-format tool has no valid interpretation of it.

This type is used by the following types:

- {ref}`SpecTypeInterfaceFunctionOrMacroDefinition`

(SpecTypeInterfaceFunctionLinkRole)=

### Interface Function Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-function`. It defines the interface function role of links.
It is used to indicate that a {ref}`SpecTypeActionRequirementItemType` item
specifies functional requirements of an
{ref}`SpecTypeInterfaceFunctionOrMacroItemType` item.

(SpecTypeInterfaceFunctionOrMacroDefinition)=

### Interface Function or Macro Definition

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes specifies a
  function definition. All explicit attributes shall be specified. The explicit
  attributes for this type are:

  attributes
  : The attribute value shall be an optional string. If the value is present,
    then it shall be the function attributes. On the attributes a
    context-sensitive substitution of item variables is performed. A function
    attribute is for example the indication that the function does not return
    to the caller.

  body
  : The attribute value shall be an {ref}`SpecTypeInterfaceFunctionBody`.

  params
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeCLanguageDeclarationFormat`. It shall be the list of
    parameter declarations of the function. On the function parameter
    declarations a context-sensitive substitution of item variables is
    performed. A macro parameter is a bare name.

  return
  : The attribute value shall be an optional string. If the value is present,
    then it shall be the function return type. On the return type a
    context-sensitive substitution of item variables is performed.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeInterfaceFunctionOrMacroDefinitionDirective`

- {ref}`SpecTypeInterfaceFunctionOrMacroDefinitionVariant`

(SpecTypeInterfaceFunctionOrMacroDefinitionDirective)=

### Interface Function or Macro Definition Directive

This set of attributes specifies a function or macro definition directive. All
explicit attributes shall be specified. The explicit attributes for this type
are:

default
: The attribute value shall be an
  {ref}`SpecTypeInterfaceFunctionOrMacroDefinition`. The default definition
  will be used if no variant-specific definition is enabled.

variants
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeInterfaceFunctionOrMacroDefinitionVariant`.

This type is used by the following types:

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

(SpecTypeInterfaceFunctionOrMacroDefinitionVariant)=

### Interface Function or Macro Definition Variant

This set of attributes specifies a function or macro definition variant. All
explicit attributes shall be specified. The explicit attributes for this type
are:

definition
: The attribute value shall be an
  {ref}`SpecTypeInterfaceFunctionOrMacroDefinition`. The definition will be
  used if the expression defined by the `enabled-by` attribute evaluates to
  true. In generated header files, the expression is evaluated by the C
  preprocessor.

enabled-by
: The attribute value shall be an {ref}`SpecTypeInterfaceEnabledByExpression`.

This type is used by the following types:

- {ref}`SpecTypeInterfaceFunctionOrMacroDefinitionDirective`

(SpecTypeInterfaceGroupIdentifier)=

### Interface Group Identifier

The value shall be a string. It shall be the identifier of the interface group.
It is the name of the Doxygen group, which starts with a letter and continues
with letters, digits, underscores and hyphens. The value shall match with the
regular expression "`^[A-Za-z][A-Za-z0-9_-]*$`".

This type is used by the following types:

- {ref}`SpecTypeInterfaceGroupItemType`

- {ref}`SpecTypeRegisterBlockHostRole`

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeInterfaceGroupMemberLinkRole)=

### Interface Group Member Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-group-member`. It defines the interface group member role
of links. A link of this role goes from an
{ref}`SpecTypeInterfaceGroupItemType` item to an
{ref}`SpecTypeRegisterBlockItemType` item. It makes the register block a member
of the group. The register block needs no link to the group, so the group may
reside in the tree of an operating system.

(SpecTypeInterfaceGroupMembershipLinkRole)=

### Interface Group Membership Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-ingroup`. It defines the interface group membership role of
links.

(SpecTypeInterfaceHeaderFileStyle)=

### Interface Header File Style

The value shall be a string. It specifies the style of a generated header file.
The value `default` denotes a file block with the Doxygen group membership, the
brief description, the copyrights, the license text and the automatically
generated warning. The value `zephyr` denotes a comment block with the
copyrights and the SPDX license identifier, and each interface in the Zephyr
style. The value shall be an element of

- "`default`", and

- "`zephyr`".

This type is used by the following types:

- {ref}`SpecTypeToolInterfaceTask`

(SpecTypeInterfaceHeaderGuard)=

### Interface Header Guard

The value shall be a string. It shall be the C preprocessor identifier of a
header guard. The value shall match with the regular expression
"`^[a-zA-Z_][a-zA-Z0-9_]*$`".

This type is used by the following types:

- {ref}`SpecTypeInterfacePlacementLinkRole`

(SpecTypeInterfaceHiddenGroupMembershipLinkRole)=

### Interface Hidden Group Membership Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-ingroup-hidden`. It defines the interface hidden group
membership role of links. This role may be used to make an interface a group
member and hide this relationship in the documentation. An example is an
optimized macro implementation of a directive which has the same name as the
corresponding directive.

(SpecTypeInterfaceHostRole)=

### Interface Host Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-host`. It defines the interface host role of links. A link
of this role goes from an {ref}`SpecTypeInterfaceHeaderFileItemType` item to an
interface item. It is the reverse of the
{ref}`SpecTypeInterfacePlacementLinkRole`. It places the interface into the
header file. An interface which a header file hosts shall have no link with the
{ref}`SpecTypeInterfacePlacementLinkRole` to a header file of the same domain.
The style of the header file presents the interface.

(SpecTypeInterfaceIncludeLinkRole)=

### Interface Include Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-include`. It defines the interface include role of links
and is used to indicate that an interface container includes another interface
container. For example, one header file includes another header file. All
explicit attributes shall be specified. The explicit attributes for this type
are:

enabled-by
: The attribute value shall be an {ref}`SpecTypeEnabledByExpression`. It shall
  define under which conditions the interface container is included.

(SpecTypeInterfaceNotes)=

### Interface Notes

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be the notes for the interface.

This type is used by the following types:

- {ref}`SpecTypeApplicationConfigurationOptionItemType`

- {ref}`SpecTypeInterfaceCompoundItemType`

- {ref}`SpecTypeInterfaceDefineItemType`

- {ref}`SpecTypeInterfaceEnumeratorItemType`

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

- {ref}`SpecTypeInterfaceTypedefItemType`

- {ref}`SpecTypeInterfaceVariableItemType`

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeInterfaceParameter)=

### Interface Parameter

This set of attributes specifies an interface parameter. All explicit
attributes shall be specified. The explicit attributes for this type are:

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

dir
: The attribute value shall be an {ref}`SpecTypeInterfaceParameterDirection`.

name
: The attribute value shall be a string. It shall be the interface parameter
  name.

This type is used by the following types:

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

- {ref}`SpecTypeInterfaceTypedefItemType`

(SpecTypeInterfaceParameterDirection)=

### Interface Parameter Direction

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It specifies the interface parameter direction.
  The value shall be an element of

  - "`in`",

  - "`out`", and

  - "`inout`".

This type is used by the following types:

- {ref}`SpecTypeInterfaceParameter`

- {ref}`SpecTypeTestRunParameter`

(SpecTypeInterfacePlacementLinkRole)=

### Interface Placement Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-placement`. It defines the interface placement role of
links. It is used to indicate that an interface definition is placed into an
interface container, for example a header file. None of the explicit attributes
is mandatory, they are all optional. The explicit attributes for this type are:

header-guard
: The attribute value shall be an {ref}`SpecTypeInterfaceHeaderGuard`. If the
  value is present, then it shall be the header guard of the header file which
  the link places into its domain, otherwise the header guard is derived from
  the path of the header file.

(SpecTypeInterfaceRegisterBlockStyle)=

### Interface Register Block Style

The value shall be a string. It specifies the style in which a header file
presents a register block. The value `default` denotes a structure of the
register block and a Doxygen group of each register. The value `zephyr` denotes
register offset defines and bit field defines of the `BIT()` and `GENMASK()`
form. The value shall be an element of

- "`default`", and

- "`zephyr`".

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockHostRole`

(SpecTypeInterfaceRegisterDomain)=

### Interface Register Domain

The value shall be a string. It specifies the address domain of a register
block. The value `device` denotes a memory-mapped device register block. The
value `memory` denotes a register block which resides in normal memory, for
example a DMA descriptor. For the `memory` value, the register block size shall
be present. The value shall be an element of

- "`device`", and

- "`memory`".

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeInterfaceReturnDirective)=

### Interface Return Directive

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes specifies an
  interface return. All explicit attributes shall be specified. The explicit
  attributes for this type are:

  return
  : The attribute value shall be an {ref}`SpecTypeInterfaceDescription`. It
    shall describe the interface return for unspecified return values.

  return-values
  : The attribute value shall be a list. Each list element shall be an
    {ref}`SpecTypeInterfaceReturnValue`.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeInterfaceFunctionOrMacroItemType`

- {ref}`SpecTypeInterfaceTypedefItemType`

(SpecTypeInterfaceReturnValue)=

### Interface Return Value

This set of attributes specifies an interface return value. All explicit
attributes shall be specified. The explicit attributes for this type are:

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

value
: The attribute value shall be a {ref}`SpecTypeBooleanOrIntegerOrString`. It
  shall be the described interface return value.

This type is used by the following types:

- {ref}`SpecTypeInterfaceReturnDirective`

(SpecTypeInterfaceTargetLinkRole)=

### Interface Target Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `interface-target`. It defines the interface target role of links. It
is used for interface forward declarations.

(SpecTypeLink)=

### Link

This set of attributes specifies a link from one specification item to another
specification item. The links in a list are ordered. The first link in the list
is processed first. All explicit attributes shall be specified. The explicit
attributes for this type are:

role
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the role of
  the link.

uid
: The attribute value shall be an {ref}`SpecTypeUID`. It shall be the absolute
  or relative UID of the link target item.

This type is refined by the following types:

- {ref}`SpecTypeAffiliationLinkRole`

- {ref}`SpecTypeBuildDependencyLinkRole`

- {ref}`SpecTypeCitationGroupMemberLinkRole`

- {ref}`SpecTypeCitationGroupUserLinkRole`

- {ref}`SpecTypeConstraintLinkRole`

- {ref}`SpecTypeDesignPropertyLinkRole`

- {ref}`SpecTypeErrataResolutionLinkRole`

- {ref}`SpecTypeFunctionImplementationLinkRole`

- {ref}`SpecTypeGlossaryLinkRole`

- {ref}`SpecTypeGlossaryMembershipLinkRole`

- {ref}`SpecTypeGlossaryRefinementLinkRole`

- {ref}`SpecTypeInterfaceEnumeratorLinkRole`

- {ref}`SpecTypeInterfaceErrorNumberLinkRole`

- {ref}`SpecTypeInterfaceFunctionLinkRole`

- {ref}`SpecTypeInterfaceGroupMemberLinkRole`

- {ref}`SpecTypeInterfaceGroupMembershipLinkRole`

- {ref}`SpecTypeInterfaceHiddenGroupMembershipLinkRole`

- {ref}`SpecTypeInterfaceHostRole`

- {ref}`SpecTypeInterfaceIncludeLinkRole`

- {ref}`SpecTypeInterfacePlacementLinkRole`

- {ref}`SpecTypeInterfaceTargetLinkRole`

- {ref}`SpecTypePlacementOrderLinkRole`

- {ref}`SpecTypeProxyMemberLinkRole`

- {ref}`SpecTypeReferenceContributorLinkRole`

- {ref}`SpecTypeReferenceLinkRole`

- {ref}`SpecTypeReferenceLocationLinkRole`

- {ref}`SpecTypeRegisterBlockBaseRole`

- {ref}`SpecTypeRegisterBlockHostRole`

- {ref}`SpecTypeRegisterBlockIncludeRole`

- {ref}`SpecTypeRequirementDispositionLinkRole`

- {ref}`SpecTypeRequirementRefinementLinkRole`

- {ref}`SpecTypeRequirementValidationLinkRole`

- {ref}`SpecTypeRuntimeMeasurementRequestLinkRole`

- {ref}`SpecTypeRuntimePerformanceLimitsLinkRole`

- {ref}`SpecTypeRuntimePerformanceLimitsProviderLinkRole`

- {ref}`SpecTypeSpecificationMemberLinkRole`

- {ref}`SpecTypeSpecificationRefinementLinkRole`

- {ref}`SpecTypeStandardTailoringLinkRole`

- {ref}`SpecTypeStatementOfComplianceLinkRole`

- {ref}`SpecTypeTestConditionLinkRole`

- {ref}`SpecTypeTestConditionProcedureLinkRole`

- {ref}`SpecTypeTestTimeoutsLinkRole`

- {ref}`SpecTypeUnitTestLinkRole`

- {ref}`SpecTypeVerificationLinkRole`

- {ref}`SpecTypeVerificationMemberLinkRole`

- {ref}`SpecTypeVerificationProviderLinkRole`

This type is used by the following types:

- {ref}`SpecTypeRootItemType`

- {ref}`SpecTypeTestCaseAction`

- {ref}`SpecTypeTestCaseCheck`

(SpecTypeMD5HexDigest)=

### MD5 Hex Digest

The value shall be a string. It shall be a MD5 digest encoded in hexadecimal
digits. The value shall match with the regular expression
"`^[A-Fa-f0-9]{32}$`".

This type is used by the following types:

- {ref}`SpecTypeCodeCoverageBranches`

- {ref}`SpecTypeCodeCoverageLine`

(SpecTypeMonth)=

### Month

The value shall be a string. It specifies a month. The value shall be an
element of

- "`January`",

- "`February`",

- "`March`",

- "`April`",

- "`May`",

- "`June`",

- "`July`",

- "`August`",

- "`September`",

- "`October`",

- "`November`", and

- "`December`".

This type is used by the following types:

- {ref}`SpecTypeArticleReference`

- {ref}`SpecTypeBookReference`

- {ref}`SpecTypeBookletReference`

- {ref}`SpecTypeConferenceProceedingsReference`

- {ref}`SpecTypeInBookReference`

- {ref}`SpecTypeInCollectionReference`

- {ref}`SpecTypeInConferenceProceedingsReference`

- {ref}`SpecTypeManualReference`

- {ref}`SpecTypeMastersOrPhDThesisReference`

- {ref}`SpecTypeMiscellaneousReference`

- {ref}`SpecTypeTechnicalReportReference`

(SpecTypeName)=

### Name

The value shall be a string. It shall be an attribute name. The value shall
match with the regular expression
"`^([a-z][a-z0-9-]*|SPDX-License-Identifier)$`".

This type is used by the following types:

- {ref}`SpecTypeApplicationConfigurationOptionItemType`

- {ref}`SpecTypeBuildItemType`

- {ref}`SpecTypeBuildRule`

- {ref}`SpecTypeBuildRules`

- {ref}`SpecTypeExternalReference`

- {ref}`SpecTypeFunctionalRequirementItemType`

- {ref}`SpecTypeGlossaryItemType`

- {ref}`SpecTypeInlineItemType`

- {ref}`SpecTypeInterfaceItemType`

- {ref}`SpecTypeLink`

- {ref}`SpecTypeNonFunctionalRequirementItemType`

- {ref}`SpecTypeRegisterDefinition`

- {ref}`SpecTypeRequirementItemType`

- {ref}`SpecTypeRequirementValidationItemType`

- {ref}`SpecTypeRootItemType`

- {ref}`SpecTypeRuntimeMeasurementParameterSet`

- {ref}`SpecTypeRuntimePerformanceParameterSet`

- {ref}`SpecTypeSpecificationAttributeValue`

- {ref}`SpecTypeSpecificationExplicitAttributes`

- {ref}`SpecTypeSpecificationGenericAttributes`

- {ref}`SpecTypeSpecificationItemType`

- {ref}`SpecTypeSpecificationList`

- {ref}`SpecTypeSpecificationRefinementLinkRole`

- {ref}`SpecTypeToolInlineItemData`

- {ref}`SpecTypeToolTask`

- {ref}`SpecTypeVerificationItemType`

(SpecTypeOptionalCLanguageFileScopeFormat)=

### Optional C Language File Scope Format

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. The text shall be C language source code at file
  scope.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeFatalErrorRequirementItemType`

- {ref}`SpecTypeRuntimeMeasurementTestItemType`

(SpecTypeOptionalCLanguageFunctionScopeFormat)=

### Optional C Language Function Scope Format

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. The text shall be C language source code at
  function scope.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementCondition`

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeActionRequirementState`

(SpecTypeOptionalInteger)=

### Optional Integer

A value of this type shall be of one of the following variants:

- The value may be an integer number.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeOptionalSHA256Digest)=

### Optional SHA256 Digest

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be a SHA256 digest encoded in base64url.
  The value shall match with the regular expression "`^[A-Za-z0-9+_=-]{44}$`".

This type is used by the following types:

- {ref}`SpecTypeReference`

(SpecTypeOptionalTextInMySTFormat)=

### Optional Text in MyST Format

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be a text in MyST format.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeConstraintItemType`

- {ref}`SpecTypeDesignTargetItemType`

- {ref}`SpecTypeFatalErrorRequirementItemType`

- {ref}`SpecTypeRequirementItemType`

- {ref}`SpecTypeRuntimeMeasurementTestItemType`

- {ref}`SpecTypeSpecificationAttributeSet`

- {ref}`SpecTypeSpecificationAttributeValue`

- {ref}`SpecTypeSpecificationBooleanValue`

- {ref}`SpecTypeSpecificationFloatingPointValue`

- {ref}`SpecTypeSpecificationGenericAttributes`

- {ref}`SpecTypeSpecificationIntegerValue`

- {ref}`SpecTypeSpecificationItemType`

- {ref}`SpecTypeSpecificationList`

- {ref}`SpecTypeSpecificationStringValue`

- {ref}`SpecTypeTestCaseAction`

- {ref}`SpecTypeTestCaseCheck`

- {ref}`SpecTypeTestCaseItemType`

- {ref}`SpecTypeTestContextMember`

- {ref}`SpecTypeTestSuiteItemType`

- {ref}`SpecTypeTestSupportMethod`

(SpecTypePlacementOrderLinkRole)=

### Placement Order Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `placement-order`. This link role defines the placement order of items
in a container item (for example an interface function in a header file or a
documentation section).

(SpecTypeProxyMemberLinkRole)=

### Proxy Member Link Role

This type refines the following types:

- {ref}`SpecTypeLink` through the `role` attribute if the value is
  `proxy-member`

- {ref}`SpecTypeLink` through the `role` attribute if the value is
  `proxy-member-default`

It defines the proxy member role of links. Items may use this role to link to
{ref}`SpecTypeProxyItemType` items.

(SpecTypeReferenceContributorField)=

### Reference Contributor Field

The value shall be a string. It shall be the field of a reference to which a
contributor contributes. The value shall be an element of

- "`author`",

- "`editor`",

- "`institution`",

- "`organization`",

- "`publisher`", and

- "`school`".

This type is used by the following types:

- {ref}`SpecTypeReferenceContributorLinkRole`

(SpecTypeReferenceContributorLinkRole)=

### Reference Contributor Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `reference-contributor`. This set of attributes specifies the
reference contributor role of links. A reference item links to the
{ref}`SpecTypePersonItemType` and {ref}`SpecTypeOrganizationItemType` items
which contribute to the work. The order of the links with the same field is the
order of the contributors in the field. The links of a field take precedence
over the attribute of the field. A manual without links for the organization
field refers to the affiliations of its authors, if there are any. These take
precedence over the attribute. A technical report does the same for the
institution field. The author field of a manual leaves out the organizations of
its organization field. The author field of a technical report leaves out the
organizations of its institution field. All explicit attributes shall be
specified. The explicit attributes for this type are:

field
: The attribute value shall be a {ref}`SpecTypeReferenceContributorField`. It
  shall be the field of the reference to which the contributor contributes.

(SpecTypeReferenceLinkRole)=

### Reference Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `reference`. Items may link to a reference or to a reference location
using this role. The link states that the referenced work is the authority for
the content of the item. The optional location attribute locates the parts of
the work the item uses. The optional label, path, and anchor attributes
identify the used parts within the work. None of the explicit attributes is
mandatory, they are all optional. The explicit attributes for this type are:

anchor
: The attribute value shall be a string. It shall be the anchor of the used
  parts within the page of the referenced work. The anchor is the fragment of
  the URL without the number sign. An example is the identifier of a section
  heading. The anchor replaces the anchor which the label yields.

label
: The attribute value shall be a string. It shall be the label to the used
  parts within the referenced work. The label format is specific to the
  referenced work. An example is a label to a document location.

location
: The attribute value shall be a string. It shall be the location of the used
  parts within the referenced work. An example is a section number.

path
: The attribute value shall be a string. It shall be the path to the component
  of the used parts within the referenced work. The path format is specific to
  the referenced work. An example is the path to a page or a part of resource
  locator.

(SpecTypeReferenceLocationLinkRole)=

### Reference Location Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `reference-location`. A reference location links to the referenced
work using this role.

(SpecTypeRegisterBitFieldEnumeratorValue)=

### Register Bit Field Enumerator Value

A value of this type shall be of one of the following variants:

- The value may be an integer number. It shall be the field value of the
  enumerator.

- The value may be a list. Each list element shall be an integer number. It
  shall be the list of field values of the enumerator. A list gives more than
  one field value for one enumerator. The first element of the list is the
  value of the generated define.

This type is used by the following types:

- {ref}`SpecTypeRegisterBitFieldEnumerators`

(SpecTypeRegisterBitFieldEnumerators)=

### Register Bit Field Enumerators

This set of attributes specifies the enumerators of a register bit field. Each
attribute name is the name of an enumerator. Each attribute value is the field
value or the field values of the enumerator. A field of the `uint` kind or the
`int` kind uses this set to name the values which are not ordinary numbers. An
enumerator name which YAML reads as a boolean needs quotes. Examples are `ON`,
`OFF`, `YES` and `NO`. Generic attributes may be specified. Each generic
attribute key shall be a string. Each generic attribute value shall be a
{ref}`SpecTypeRegisterBitFieldEnumeratorValue`.

This type is used by the following types:

- {ref}`SpecTypeRegisterBitsDefinition`

(SpecTypeRegisterBitFieldKind)=

### Register Bit Field Kind

The value shall be a string. It specifies what the bits of a register bit field
encode. The following values are defined:

- `uint`: The field encodes an unsigned integer.

- `int`: The field encodes a signed integer in two's complement representation.

- `enum`: The field encodes a fixed set of codes. The
  {ref}`SpecTypeRegisterBitFieldEnumerators` names the codes.

- `bool`: The field is a flag of one bit.

- `bits`: The bits of the field are independent of each other.

- `reserved`: The field has no domain. The value shall be an element of

- "`uint`",

- "`int`",

- "`enum`",

- "`bool`",

- "`bits`", and

- "`reserved`".

This type is used by the following types:

- {ref}`SpecTypeRegisterBitsDefinition`

(SpecTypeRegisterBitFieldProperty)=

### Register Bit Field Property

The value shall be a string. It specifies one property of a register bit field.
The following values are defined:

- `r`: A read of the field is defined.

- `w`: A write to the field is defined.

- `w1c`: A write of one to a bit of the field clears the bit.

- `w1s`: A write of one to a bit of the field sets the bit.

- `rc`: A read of the field clears the field.

- `wc`: A write to the field clears the field. The GRLIB IP Core User's Manual
  uses `wc` for a field which a write of one clears. That field is `w1c` here.

- `pop`: A read of the field removes an element from a queue.

- `push`: A write to the field adds an element to a queue.

- `cas`: A write to the field uses a compare and swap protocol.

- `cond`: An access to the field is valid only under a condition. The
  description of the field states the condition. The value shall be an element
  of

- "`r`",

- "`w`",

- "`w1c`",

- "`w1s`",

- "`rc`",

- "`wc`",

- "`pop`",

- "`push`",

- "`cas`", and

- "`cond`".

This type is used by the following types:

- {ref}`SpecTypeRegisterBitsDefinition`

(SpecTypeRegisterBitFieldResetValue)=

### Register Bit Field Reset Value

A value of this type shall be of one of the following variants:

- The value may be an integer number. It shall be the value of the register bit
  field after a reset.

- The value may be a string. It specifies the state of a register bit field
  after a reset. The following values are defined:

  - `not-reset`: A reset does not change the field.

  - `external`: The field takes its value from outside the device.

  - `undefined`: The value of the field after a reset is not defined. The value
    shall be an element of

  - "`not-reset`",

  - "`external`", and

  - "`undefined`".

This type is used by the following types:

- {ref}`SpecTypeRegisterBitsDefinition`

(SpecTypeRegisterBitsDefinition)=

### Register Bits Definition

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes specifies a
  register bit field. Single bits are bit fields with a width of one. The
  `count`, `enum`, `first-index`, `kind`, `range`, `reset`, `scale`, `stride`
  and `unit` attributes are optional. An attribute which has no value is
  absent.

  A count greater than one specifies a run of bit fields. The field of the
  index `i` starts at bit `start + stride * ( i - first-index )`. The index
  runs from `first-index` to `first-index + count - 1`. The name is the base of
  the run and carries no index. The following explicit attributes are
  mandatory:

  - `brief`

  - `description`

  - `name`

  - `properties`

  - `start`

  - `width`

  The explicit attributes for this type are:

  brief
  : The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

  count
  : The attribute value shall be an integer number. It shall be the count of
    the bit fields of the run. The manual gives a run of bit fields one name
    and a decimal index. A field which has no count is a run of one.

  description
  : The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

  enum
  : The attribute value shall be a {ref}`SpecTypeRegisterBitFieldEnumerators`.

  first-index
  : The attribute value shall be an integer number. It shall be the index which
    the manual gives to the bit field at the start bit. The default is `0`.

  kind
  : The attribute value shall be a {ref}`SpecTypeRegisterBitFieldKind`.

  name
  : The attribute value shall be a string. It shall be the name of the register
    bit field.

  properties
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeRegisterBitFieldProperty`. It shall be the list of the
    properties of the bit field. A property states what an access to the field
    does.

  range
  : The attribute value shall be a list. Each list element shall be an integer
    number.

  reset
  : The attribute value shall be a {ref}`SpecTypeRegisterBitFieldResetValue`.

  scale
  : The attribute value shall be a string. It shall be the expression which
    computes the quantity from the value of the bit field. The expression uses
    the Python syntax. The name `value` denotes the value of the bit field. An
    example is `value + 1`.

  start
  : The attribute value shall be an integer number. It shall be the start bit
    of the bit field. Bit `0` is the least-significant bit. A run starts the
    field of the first index at this bit.

  stride
  : The attribute value shall be an integer number. It shall be the bit step
    from one index of the run to the next. A negative stride counts down the
    register. The default is the width of the bit field.

  unit
  : The attribute value shall be a string. It shall be the unit of the quantity
    which the bit field encodes. An example is `bytes`. Write the unit as one
    word.

  width
  : The attribute value shall be an integer number. It shall be the width in
    bits of the bit field.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeRegisterBitsDefinitionDirective`

- {ref}`SpecTypeRegisterBitsDefinitionVariant`

(SpecTypeRegisterBitsDefinitionDirective)=

### Register Bits Definition Directive

This set of attributes specifies a register bits directive. All explicit
attributes shall be specified. The explicit attributes for this type are:

default
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterBitsDefinition`. The default definition will be used if
  no variant-specific definition is enabled.

variants
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterBitsDefinitionVariant`.

This type is used by the following types:

- {ref}`SpecTypeRegisterDefinition`

(SpecTypeRegisterBitsDefinitionVariant)=

### Register Bits Definition Variant

This set of attributes specifies a register bits variant. All explicit
attributes shall be specified. The explicit attributes for this type are:

definition
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterBitsDefinition`. The definition will be used if the
  expression defined by the `enabled-by` attribute evaluates to true. In
  generated header files, the expression is evaluated by the C preprocessor.

enabled-by
: The attribute value shall be an {ref}`SpecTypeInterfaceEnabledByExpression`.

This type is used by the following types:

- {ref}`SpecTypeRegisterBitsDefinitionDirective`

(SpecTypeRegisterBlockBaseRole)=

### Register Block Base Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `register-block-base`. It defines the register block base role of
links. A link of this role goes from a derived
{ref}`SpecTypeRegisterBlockItemType` item to its base register block. A
register block shall have at most one link of this role. The derived register
block starts with the registers, the members and the included register blocks
of its base. A register of the name of a base register replaces the base
register. A member at the offset of a base member replaces the base member.

(SpecTypeRegisterBlockHostRole)=

### Register Block Host Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `register-block-host`. It defines the register block host role of
links. A link of this role goes from an
{ref}`SpecTypeInterfaceHeaderFileItemType` item to an
{ref}`SpecTypeRegisterBlockItemType` item. It places the register block into
the header file. A register block which a header file hosts shall have no link
with the {ref}`SpecTypeInterfacePlacementLinkRole` to a header file of the same
domain. In the domain of such a link, the placement applies and the values of
the host links do not. Several header files may host one register block. Only
the `style` attribute is mandatory. The explicit attributes for this type are:

identifier
: The attribute value shall be an {ref}`SpecTypeInterfaceGroupIdentifier`. If
  the value is present, then it shall be the identifier of the interface group
  of the register block in the header file, otherwise the `identifier`
  attribute of the register block is the identifier.

prefix
: The attribute value shall be a string. If the value is present, then it will
  be used to prefix the register offset defines and the register bit field
  names in the header file, otherwise the prefixes of the register block will
  be used.

register-block-group
: The attribute value shall be a string. If the value is present, then it shall
  be the name of the interface group of the register block in the header file,
  otherwise the `register-block-group` attribute of the register block is the
  name.

style
: The attribute value shall be an {ref}`SpecTypeInterfaceRegisterBlockStyle`.
  It shall be the style in which the header file presents the register block.

(SpecTypeRegisterBlockIncludeRole)=

### Register Block Include Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `register-block-include`. It defines the register block include role
of links. Links of this role are used to build register blocks using other
register blocks. All explicit attributes shall be specified. The explicit
attributes for this type are:

name
: The attribute value shall be a string. It shall be a name to identify the
  included register block within the item. The name shall be unique within the
  scope of the item links of this role and the {ref}`SpecTypeRegisterList`.

(SpecTypeRegisterBlockMemberDefinition)=

### Register Block Member Definition

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes specifies a
  register block member definition. All explicit attributes shall be specified.
  The explicit attributes for this type are:

  count
  : The attribute value shall be an integer number. It shall be the count of
    registers of the register block member.

  name
  : The attribute value shall be a {ref}`SpecTypeRegisterName`.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockMemberDefinitionDirective`

- {ref}`SpecTypeRegisterBlockMemberDefinitionVariant`

(SpecTypeRegisterBlockMemberDefinitionDirective)=

### Register Block Member Definition Directive

This set of attributes specifies a register block member definition directive.
All explicit attributes shall be specified. The explicit attributes for this
type are:

default
: The attribute value shall be a {ref}`SpecTypeRegisterBlockMemberDefinition`.
  The default definition will be used if no variant-specific definition is
  enabled.

offset
: The attribute value shall be a {ref}`SpecTypeRegisterBlockOffset`. It shall
  be the address of the register block member relative to the base address of
  the register block.

variants
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterBlockMemberDefinitionVariant`.

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeRegisterBlockMemberDefinitionVariant)=

### Register Block Member Definition Variant

This set of attributes specifies a register block member definition variant.
All explicit attributes shall be specified. The explicit attributes for this
type are:

definition
: The attribute value shall be a {ref}`SpecTypeRegisterBlockMemberDefinition`.
  The definition will be used if the expression defined by the `enabled-by`
  attribute evaluates to true. In generated header files, the expression is
  evaluated by the C preprocessor.

enabled-by
: The attribute value shall be an {ref}`SpecTypeInterfaceEnabledByExpression`.

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockMemberDefinitionDirective`

(SpecTypeRegisterBlockOffset)=

### Register Block Offset

The value shall be an integer number.

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockMemberDefinitionDirective`

(SpecTypeRegisterDefinition)=

### Register Definition

This set of attributes specifies a register. The `locator` attribute is
optional. An attribute which has no value is absent. The following explicit
attributes are mandatory:

- `bits`

- `brief`

- `description`

- `name`

- `width`

The explicit attributes for this type are:

bits
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeRegisterBitsDefinitionDirective`.

brief
: The attribute value shall be an {ref}`SpecTypeInterfaceBriefDescription`.

description
: The attribute value shall be an {ref}`SpecTypeInterfaceDescription`.

locator
: The attribute value shall be a string. It shall be the place of the register
  within the work of a link with the `reference` role. The format of the place
  is specific to the work. An example is `41.7.2, p. 1389`.

name
: The attribute value shall be a string. It shall be the name to identify the
  register definition. The name shall be unique within the scope of the
  {ref}`SpecTypeRegisterBlockIncludeRole` links of the item and the
  {ref}`SpecTypeRegisterList`.

width
: The attribute value shall be an integer number. It shall be the width of the
  register in bits.

In addition to the explicit attributes, generic attributes may be specified.
Each generic attribute key shall be a {ref}`SpecTypeName`. The attribute value
may have any type.

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockItemType`

(SpecTypeRegisterName)=

### Register Name

The value shall be a string. The name consists either of an identifier, or an
identifier and an alias. The identifier and alias are separated by a colon
(`:`). The identifier shall match with the name of a register definition of the
item (see {ref}`SpecTypeRegisterDefinition`) or the name of a register block
include of the item (see {ref}`SpecTypeRegisterBlockIncludeRole`). If no alias
is specified, then the identifier is used for the register block member name,
otherwise the alias is used. If the register block member names are not unique
within the item, then a postfix number is appended to the names. The number
starts with zero for each set of names. The value shall match with the regular
expression "`^[a-zA-Z_][a-zA-Z0-9_]*(:[a-zA-Z_][a-zA-Z0-9_]*)?$`".

This type is used by the following types:

- {ref}`SpecTypeRegisterBlockMemberDefinition`

(SpecTypeRequirementDesignGroupIdentifier)=

### Requirement Design Group Identifier

A value of this type shall be of one of the following variants:

- There may be no value (null).

- The value may be a string. It shall be the identifier of the requirement
  design group. The value shall match with the regular expression
  "`^[a-zA-Z0-9_]*$`".

This type is used by the following types:

- {ref}`SpecTypeDesignGroupRequirementItemType`

(SpecTypeRequirementDispositionKind)=

### Requirement Disposition Kind

The value shall be a string. It specifies the disposition of a requirement
which the software product does not satisfy.

The value `not-applicable` states that the condition which the requirement
governs cannot arise in the specified configuration. For example, a hardware
erratum concerns a device which the software product does not drive. The
condition of that requirement never arises.

The value `tailored-out` states that the tailoring of the specification
excluded the requirement from the specified scope. For example, a standard
recommends a behaviour and the specified scope leaves it out. ECSS-Q-ST-80C
Rev.2 clause 3.4 expects this value for a recommendation which the tailoring
turns into no requirement.

The value `not-met` states that the requirement applies and the software
product does not satisfy it. For example, a standard requires a behaviour and
the software product does not implement it. ECSS-S-ST-00-01C Rev.1 clause
2.3.160 calls the non-fulfilment of a requirement a nonconformance. A project
which follows ECSS handles it through the nonconformance control system of
ECSS-Q-ST-10-09C Rev.1, which ECSS-Q-ST-80C Rev.2 clause 5.2.6.1 makes
applicable to software. The disposition records the claim. It replaces neither
the nonconformance report nor the waiver which that system asks for.

ECSS-S-ST-00-01C Rev.1 gives each claim a term of its own. Clause 2.3.236 names
the first two values a result of tailoring. An auditor answers each of the
three differently, so the attribute records the claim and the text does not.

The three dispositions carry the same attributes, so the value is an attribute
of the item and not a refinement of the item type. The value shall be an
element of

- "`not-applicable`",

- "`not-met`", and

- "`tailored-out`".

This type is used by the following types:

- {ref}`SpecTypeRequirementDispositionItemType`

(SpecTypeRequirementDispositionLinkRole)=

### Requirement Disposition Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `requirement-disposition`. It defines the requirement disposition role
of links. The link target shall be the requirement which the disposition
answers.

The role differs from the requirement validation role because the two claims
differ. A validation states that the software product satisfies the
requirement. A disposition states that it does not, and gives the reason. A
report of the unsatisfied requirements is therefore a query over one role.

(SpecTypeRequirementRefinementLinkRole)=

### Requirement Refinement Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `requirement-refinement`. It defines the requirement refinement role
of links.

(SpecTypeRequirementText)=

### Requirement Text

The value shall be a string. It shall state a requirement or constraint. The
text should not use one of the following words or phrases:

- acceptable

- adequate

- almost always

- and/or

- appropriate

- approximately

- as far as possible

- as much as practicable

- best

- best possible

- easy

- efficient

- e.g.

- enable

- enough

- etc.

- few

- first rate

- flexible

- generally

- goal

- graceful

- great

- greatest

- ideally

- i.e.

- if possible

- in most cases

- large

- many

- maximize

- minimize

- most

- multiple

- necessary

- numerous

- optimize

- ought to

- probably

- quick

- rapid

- reasonably

- relevant

- robust

- satisfactory

- several

- shall be included but not limited to

- simple

- small

- some

- state of the art

- sufficient

- suitable

- support

- systematically

- transparent

- typical

- user friendly

- usually

- versatile

- when necessary

This type is used by the following types:

- {ref}`SpecTypeActionRequirementState`

- {ref}`SpecTypeApplicationConfigurationGroupItemType`

- {ref}`SpecTypeConstraintItemType`

- {ref}`SpecTypeInterfaceGroupItemType`

- {ref}`SpecTypeRequirementItemType`

(SpecTypeRequirementValidationLinkRole)=

### Requirement Validation Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `validation`. It defines the requirement validation role of links.

(SpecTypeRuntimeMeasurementEnvironmentName)=

### Runtime Measurement Environment Name

The value shall be a string. It specifies the runtime measurement environment
name. The value

- shall be an element of

  - "`FullCache`",

  - "`HotCache`", and

  - "`DirtyCache`",

- or, shall match with the regular expression "`^Load/[1-9][0-9]*$`".

This type is used by the following types:

- {ref}`SpecTypeRuntimeMeasurementEnvironmentTable`

(SpecTypeRuntimeMeasurementEnvironmentTable)=

### Runtime Measurement Environment Table

This set of attributes provides runtime performance limits for a set of runtime
measurement environments. Generic attributes may be specified. Each generic
attribute key shall be a {ref}`SpecTypeRuntimeMeasurementEnvironmentName`. Each
generic attribute value shall be a {ref}`SpecTypeRuntimeMeasurementValueTable`.

This type is used by the following types:

- {ref}`SpecTypeRuntimePerformanceLimitsLinkRole`

(SpecTypeRuntimeMeasurementParameterSet)=

### Runtime Measurement Parameter Set

This set of attributes defines parameters of the runtime measurement test case.
All explicit attributes shall be specified. The explicit attributes for this
type are:

sample-count
: The attribute value shall be an integer number. It shall be the sample count
  of the runtime measurement context.

In addition to the explicit attributes, generic attributes may be specified.
Each generic attribute key shall be a {ref}`SpecTypeName`. The attribute value
may have any type.

This type is used by the following types:

- {ref}`SpecTypeRuntimeMeasurementTestItemType`

(SpecTypeRuntimeMeasurementRequestLinkRole)=

### Runtime Measurement Request Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `runtime-measurement-request`. It defines the runtime measurement
request role of links. The link target shall be a
{ref}`SpecTypeRuntimeMeasurementTestItemType` item.

(SpecTypeRuntimeMeasurementValueKind)=

### Runtime Measurement Value Kind

The value shall be a string. It specifies the kind of a runtime measurement
value. The value shall be an element of

- "`max-lower-bound`",

- "`max-upper-bound`",

- "`mean-lower-bound`",

- "`mean-upper-bound`",

- "`median-lower-bound`",

- "`median-upper-bound`",

- "`min-lower-bound`", and

- "`min-upper-bound`".

This type is used by the following types:

- {ref}`SpecTypeRuntimeMeasurementValueTable`

(SpecTypeRuntimeMeasurementValueTable)=

### Runtime Measurement Value Table

This set of attributes provides a set of runtime measurement values each of a
specified kind. The unit of the values shall be one second. Generic attributes
may be specified. Each generic attribute key shall be a
{ref}`SpecTypeRuntimeMeasurementValueKind`. Each generic attribute value shall
be a floating-point number.

This type is used by the following types:

- {ref}`SpecTypeRuntimeMeasurementEnvironmentTable`

(SpecTypeRuntimePerformanceLimitsLinkRole)=

### Runtime Performance Limits Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `performance-runtime-limits`. It defines the runtime performance
limits role of links. Links of this role shall reference
{ref}`SpecTypeRuntimePerformanceRequirementItemType` items. All explicit
attributes shall be specified. The explicit attributes for this type are:

limits
: The attribute value shall be a
  {ref}`SpecTypeRuntimeMeasurementEnvironmentTable`.

(SpecTypeRuntimePerformanceLimitsProviderLinkRole)=

### Runtime Performance Limits Provider Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `performance-runtime-limits-provider`. It defines the runtime
performance limits provider role of links. Links of this role shall reference
{ref}`SpecTypeRuntimePerformanceLimitsProviderItemType` items.

(SpecTypeRuntimePerformanceParameterSet)=

### Runtime Performance Parameter Set

This set of attributes defines parameters of the runtime performance
requirement. Generic attributes may be specified. Each generic attribute key
shall be a {ref}`SpecTypeName`. The attribute value may have any type.

This type is used by the following types:

- {ref}`SpecTypeRuntimePerformanceRequirementItemType`

(SpecTypeSHA256Digest)=

### SHA256 Digest

The value shall be a string. It shall be a SHA256 digest encoded in base64url.
The value shall match with the regular expression "`^[A-Za-z0-9+_=-]{44}$`".

This type is used by the following types:

- {ref}`SpecTypeExternalFileReference`

(SpecTypeSPDXLicenseExpression)=

### SPDX License Expression

The value shall be a string. It shall be an SPDX license expression as defined
by SPDX 2.3, section "SPDX license expressions". Every identifier shall be on
the SPDX License List or it shall be a license reference such as
`LicenseRef-ECSS`. Every identifier shall be in its canonical form, so a
deprecated form such as `GPL-2.0+` is invalid. A work takes one license, so an
expression of `A AND B` permits no work.

This type is used by the following types:

- {ref}`SpecTypeRootItemType`

(SpecTypeSPDXLicenseIdentifier)=

### SPDX License Identifier

The value shall be a string. It shall be a single SPDX license identifier. The
identifier shall be on the SPDX License List or it shall be a license reference
such as `LicenseRef-ECSS`.

This type is used by the following types:

- {ref}`SpecTypeLicenseItemType`

- {ref}`SpecTypeToolApplicationConfigurationTask`

- {ref}`SpecTypeToolDoxygenGlossaryTask`

- {ref}`SpecTypeToolGlossaryTask`

- {ref}`SpecTypeToolInterfaceDocumentationTask`

- {ref}`SpecTypeToolInterfaceTask`

- {ref}`SpecTypeToolSpecificationDocumentationTask`

- {ref}`SpecTypeToolTargetLicense`

- {ref}`SpecTypeToolValidationTask`

(SpecTypeSpecificationAttributeSet)=

### Specification Attribute Set

This set of attributes specifies a set of attributes. The following explicit
attributes are mandatory:

- `attributes`

- `description`

- `mandatory-attributes`

The explicit attributes for this type are:

attributes
: The attribute value shall be a
  {ref}`SpecTypeSpecificationExplicitAttributes`. It shall specify the explicit
  attributes of the attribute set.

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the attribute set.

format
: The attribute value shall be a {ref}`SpecTypeSpecificationValueFormat`. This
  optional attribute defines the format of the attribute set.

generic-attributes
: The attribute value shall be a {ref}`SpecTypeSpecificationGenericAttributes`.
  It shall specify the generic attributes of the attribute set.

mandatory-attributes
: The attribute value shall be a
  {ref}`SpecTypeSpecificationMandatoryAttributes`. It shall specify the
  mandatory attributes of the attribute set.

This type is used by the following types:

- {ref}`SpecTypeSpecificationInformation`

(SpecTypeSpecificationAttributeValue)=

### Specification Attribute Value

This set of attributes specifies an attribute value. All explicit attributes
shall be specified. The explicit attributes for this type are:

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the attribute value.

spec-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  specification type of the attribute value.

This type is used by the following types:

- {ref}`SpecTypeSpecificationExplicitAttributes`

(SpecTypeSpecificationBooleanValue)=

### Specification Boolean Value

This attribute set specifies a boolean value. Only the `description` attribute
is mandatory. The explicit attributes for this type are:

assert
: The attribute value shall be a boolean. This optional attribute defines the
  value constraint of the specified boolean value. If the value of the assert
  attribute is true, then the value of the specified boolean value shall be
  true. If the value of the assert attribute is false, then the value of the
  specified boolean value shall be false. In case the assert attribute is not
  present, then the value of the specified boolean value may be true or false.

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the specified boolean value.

This type is used by the following types:

- {ref}`SpecTypeSpecificationInformation`

(SpecTypeSpecificationCLanguageFormat)=

### Specification C Language Format

This type refines the {ref}`SpecTypeSpecificationValueFormat` through the
`type` attribute if the value is `clang`. This set of attributes specifies a C
language source code formatting. The following explicit attributes are
mandatory:

- `scope`

- `style`

The explicit attributes for this type are:

scope
: The attribute value shall be a string. It shall be the formatting scope. The
  scope `file` formats the value as it is. The scope `function` formats the
  value in a function definition and returns the text of the function body. The
  scope `declaration` formats the value as it is and returns it as a single
  line without a trailing newline. The value stays unchanged where the result
  of the tool has more than one line.

skip
: The attribute value shall be a
  {ref}`SpecTypeSpecificationCLanguageFormatSkip`.

style
: The attribute value shall be a string. It shall be the formatting style. The
  formatting style is used to lookup the value for the `--style=<value>` option
  for the `clang-format` tool invocation.

(SpecTypeSpecificationCLanguageFormatSkip)=

### Specification C Language Format Skip

This set of attributes specifies the condition under which a C language source
code formatting is skipped. A value of a language for which the clang-format
tool has no valid interpretation needs such a condition. All explicit
attributes shall be specified. The explicit attributes for this type are:

path
: The attribute value shall be a string. It shall be the path to the item
  attribute which decides the skip.

values
: The attribute value shall be a list of strings. It shall be the list of
  values of the item attribute for which the formatter returns the value
  unchanged.

This type is used by the following types:

- {ref}`SpecTypeSpecificationCLanguageFormat`

(SpecTypeSpecificationExplicitAttributes)=

### Specification Explicit Attributes

Generic attributes may be specified. Each generic attribute key shall be a
{ref}`SpecTypeName`. Each generic attribute value shall be a
{ref}`SpecTypeSpecificationAttributeValue`. Each generic attribute specifies an
explicit attribute of the attribute set. The key of the each generic attribute
defines the attribute key of the explicit attribute.

This type is used by the following types:

- {ref}`SpecTypeSpecificationAttributeSet`

(SpecTypeSpecificationFloatingPointValue)=

### Specification Floating-Point Value

This set of attributes specifies a floating-point value. Only the `description`
attribute is mandatory. The explicit attributes for this type are:

assert
: The attribute value shall be a {ref}`SpecTypeFloatingPointAssert`. This
  optional attribute defines the value constraints of the specified
  floating-point value. In case the assert attribute is not present, then the
  value of the specified floating-point value may be every valid floating-point
  number.

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the specified floating-point value.

This type is used by the following types:

- {ref}`SpecTypeSpecificationInformation`

(SpecTypeSpecificationGenericAttributes)=

### Specification Generic Attributes

This set of attributes specifies generic attributes. Generic attributes are
attributes which are not explicitly specified by
{ref}`SpecTypeSpecificationExplicitAttributes`. They are restricted to uniform
attribute key and value types. All explicit attributes shall be specified. The
explicit attributes for this type are:

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the generic attributes.

key-spec-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  specification type of the generic attribute keys.

value-spec-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  specification type of the generic attribute values.

This type is used by the following types:

- {ref}`SpecTypeSpecificationAttributeSet`

(SpecTypeSpecificationInformation)=

### Specification Information

This set of attributes specifies attribute values. At least one of the explicit
attributes shall be specified. The explicit attributes for this type are:

bool
: The attribute value shall be a {ref}`SpecTypeSpecificationBooleanValue`. It
  shall specify a boolean value.

dict
: The attribute value shall be a {ref}`SpecTypeSpecificationAttributeSet`. It
  shall specify a set of attributes.

float
: The attribute value shall be a
  {ref}`SpecTypeSpecificationFloatingPointValue`. It shall specify a
  floating-point value.

int
: The attribute value shall be a {ref}`SpecTypeSpecificationIntegerValue`. It
  shall specify an integer value.

list
: The attribute value shall be a {ref}`SpecTypeSpecificationList`. It shall
  specify a list of attributes or values.

none
: The attribute shall have no value. It specifies that no value is required.

str
: The attribute value shall be a {ref}`SpecTypeSpecificationStringValue`. It
  shall specify a string.

This type is used by the following types:

- {ref}`SpecTypeSpecificationItemType`

(SpecTypeSpecificationIntegerFormatAttribute)=

### Specification Integer Format Attribute

This type refines the {ref}`SpecTypeSpecificationValueFormat` through the
`type` attribute if the value is `int-format-attribute`. This set of attributes
specifies a Python format string for integer values through an attribute path
and an optional default Python format string. Only the `path` attribute is
mandatory. The explicit attributes for this type are:

default
: The attribute value shall be a string. It shall be the optional default
  Python format string used to format an integer value.

path
: The attribute value shall be a string. It shall be the path to the item
  attribute providing the Python format string used to format an integer value.

(SpecTypeSpecificationIntegerFormatString)=

### Specification Integer Format String

This type refines the {ref}`SpecTypeSpecificationValueFormat` through the
`type` attribute if the value is `int-format-string`. This set of attributes
specifies a format string for integer values. All explicit attributes shall be
specified. The explicit attributes for this type are:

format
: The attribute value shall be a string. It shall be the Python format string
  used to format the integer value.

(SpecTypeSpecificationIntegerValue)=

### Specification Integer Value

This set of attributes specifies an integer value. Only the `description`
attribute is mandatory. The explicit attributes for this type are:

assert
: The attribute value shall be an {ref}`SpecTypeIntegerAssert`. This optional
  attribute defines the value constraints of the specified integer value. In
  case the assert attribute is not present, then the value of the specified
  integer value may be every valid integer number.

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the specified integer value.

format
: The attribute value shall be a {ref}`SpecTypeSpecificationValueFormat`. This
  optional attribute defines the format of the integer.

This type is used by the following types:

- {ref}`SpecTypeSpecificationInformation`

(SpecTypeSpecificationList)=

### Specification List

This set of attributes specifies a list of attributes or values. The following
explicit attributes are mandatory:

- `description`

- `spec-type`

The explicit attributes for this type are:

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the list.

format
: The attribute value shall be a {ref}`SpecTypeSpecificationValueFormat`. This
  optional attribute defines the format of the string.

spec-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  specification type of elements of the list.

This type is used by the following types:

- {ref}`SpecTypeSpecificationInformation`

(SpecTypeSpecificationListOrderFormat)=

### Specification List Order Format

This type refines the {ref}`SpecTypeSpecificationValueFormat` through the
`type` attribute if the value is `list-order`. This set of attributes specifies
an ordering of dictionary keys according to a list with one attribute having
values matching with the dictionary keys. All explicit attributes shall be
specified. The explicit attributes for this type are:

key
: The attribute value shall be a string. It shall be the key to the value of a
  list element which matches with a dictionary key.

path
: The attribute value shall be a string. It shall be the path to the list
  defining the dictionary key order.

(SpecTypeSpecificationMandatoryAttributes)=

### Specification Mandatory Attributes

It defines which explicit attributes are mandatory.

A value of this type shall be of one of the following variants:

- The value may be a list. Each list element shall be a {ref}`SpecTypeName`.
  The list defines the mandatory attributes through their key names.

- The value may be a string. It defines how many explicit attributes are
  mandatory. If `none` is used, then none of the explicit attributes is
  mandatory, they are all optional. The value shall be an element of

  - "`all`",

  - "`at-least-one`",

  - "`at-most-one`",

  - "`exactly-one`", and

  - "`none`".

This type is used by the following types:

- {ref}`SpecTypeSpecificationAttributeSet`

(SpecTypeSpecificationMemberLinkRole)=

### Specification Member Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `spec-member`. It defines the specification membership role of links.

(SpecTypeSpecificationMySTFormat)=

### Specification MyST Format

This type refines the {ref}`SpecTypeSpecificationValueFormat` through the
`type` attribute if the value is `myst`. This set of attributes specifies a
MyST formatting.

(SpecTypeSpecificationRefinementLinkRole)=

### Specification Refinement Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `spec-refinement`. It defines the specification refinement role of
links. All explicit attributes shall be specified. The explicit attributes for
this type are:

spec-key
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  specification type refinement attribute key of the specification refinement.

spec-value
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the
  specification type refinement attribute value of the specification
  refinement.

(SpecTypeSpecificationSortedOrUniqueListFormat)=

### Specification Sorted or Unique List Format

This type refines the following types:

- {ref}`SpecTypeSpecificationValueFormat` through the `type` attribute if the
  value is `sorted`

- {ref}`SpecTypeSpecificationValueFormat` through the `type` attribute if the
  value is `unique`

This set of attributes specifies the sorted and unique formatting for lists.

(SpecTypeSpecificationStringValue)=

### Specification String Value

This set of attributes specifies a string. Only the `description` attribute is
mandatory. The explicit attributes for this type are:

assert
: The attribute value shall be a {ref}`SpecTypeStringAssert`. This optional
  attribute defines the constraints of the specified string. In case the assert
  attribute is not present, then the specified string may be every valid
  string.

description
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the description of the specified string attribute.

format
: The attribute value shall be a {ref}`SpecTypeSpecificationValueFormat`. This
  optional attribute defines the format of the string.

This type is used by the following types:

- {ref}`SpecTypeSpecificationInformation`

(SpecTypeSpecificationValueFormat)=

### Specification Value Format

This set of attributes specifies a specification item value format. All
explicit attributes shall be specified. The explicit attributes for this type
are:

type
: The attribute value shall be a string. It shall be the format type.

This type is refined by the following types:

- {ref}`SpecTypeSpecificationCLanguageFormat`

- {ref}`SpecTypeSpecificationIntegerFormatAttribute`

- {ref}`SpecTypeSpecificationIntegerFormatString`

- {ref}`SpecTypeSpecificationListOrderFormat`

- {ref}`SpecTypeSpecificationMySTFormat`

- {ref}`SpecTypeSpecificationSortedOrUniqueListFormat`

This type is used by the following types:

- {ref}`SpecTypeSpecificationAttributeSet`

- {ref}`SpecTypeSpecificationIntegerValue`

- {ref}`SpecTypeSpecificationList`

- {ref}`SpecTypeSpecificationStringValue`

(SpecTypeStandardTailoringLinkRole)=

### Standard Tailoring Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `standard-tailoring`. It defines the standard tailoring role of links.
The link target shall be a {ref}`SpecTypeStandardItemType` item.

(SpecTypeStatementOfComplianceLinkRole)=

### Statement of Compliance Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `statement-of-compliance`. It defines the statement of compliance role
of links. The link target shall be an {ref}`SpecTypeECSSRequirementItemType`
item, an {ref}`SpecTypeECSSAnnexItemType` item, or a
{ref}`SpecTypeStandardItemType` item. The statement of compliance of an annex
or a standard applies to each of its {ref}`SpecTypeECSSRequirementItemType`
items which has no statement of compliance of its own. All explicit attributes
shall be specified. The explicit attributes for this type are:

customer-status
: The attribute value shall be a {ref}`SpecTypeStatementOfComplianceStatus`. It
  shall be the status of compliance requested by the customer.

supplier-status
: The attribute value shall be a {ref}`SpecTypeStatementOfComplianceStatus`. It
  shall be the status of compliance offered by the supplier.

(SpecTypeStatementOfComplianceStatus)=

### Statement of Compliance Status

The value shall be a string. It specifies the status of a statement of
compliance. The value shall be an element of

- "`N`",

- "`Y`",

- "`N/A`",

- "`US`", and

- "`Ye`".

This type is used by the following types:

- {ref}`SpecTypeStatementOfComplianceLinkRole`

(SpecTypeStringAssert)=

### String Assert

A value of this type shall be an expression which asserts that the string of
the specified attribute satisfies the required constraints.

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. Each attribute defines an operator.
  Exactly one of the explicit attributes shall be specified. The explicit
  attributes for this type are:

  and
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeStringAssert`. The *and* operator evaluates to the *logical
    and* of the evaluation results of the expressions in the list.

  contains
  : The attribute value shall be a list of strings. The *contains* operator
    evaluates to true, if the string to check converted to lower case with all
    white space characters converted to a single space character contains a
    string of the list of strings of this attribute, otherwise to false.

  eq
  : The attribute value shall be a string. The *eq* operator evaluates to true,
    if the string to check is equal to the value of this attribute, otherwise
    to false.

  ge
  : The attribute value shall be a string. The *ge* operator evaluates to true,
    if the string to check is greater than or equal to the value of this
    attribute, otherwise to false.

  gt
  : The attribute value shall be a string. The *gt* operator evaluates to true,
    if the string to check is greater than the value of this attribute,
    otherwise to false.

  in
  : The attribute value shall be a list of strings. The *in* operator evaluates
    to true, if the string to check is contained in the list of strings of this
    attribute, otherwise to false.

  le
  : The attribute value shall be a string. The *le* operator evaluates to true,
    if the string to check is less than or equal to the value of this
    attribute, otherwise to false.

  lt
  : The attribute value shall be a string. The *lt* operator evaluates to true,
    if the string to check is less than the value of this attribute, otherwise
    to false.

  ne
  : The attribute value shall be a string. The *ne* operator evaluates to true,
    if the string to check is not equal to the value of this attribute,
    otherwise to false.

  not
  : The attribute value shall be a {ref}`SpecTypeStringAssert`. The *not*
    operator evaluates to the *logical not* of the evaluation results of the
    expression.

  or
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeStringAssert`. The *or* operator evaluates to the *logical
    or* of the evaluation results of the expressions in the list.

  re
  : The attribute value shall be a string. The *re* operator evaluates to true,
    if the string to check matches with the regular expression of this
    attribute, otherwise to false.

  uid
  : The attribute shall have no value. The *uid* operator evaluates to true, if
    the string is a valid UID, otherwise to false.

- The value may be a list. Each list element shall be a
  {ref}`SpecTypeStringAssert`. This list of expressions evaluates to the
  *logical or* of the evaluation results of the expressions in the list.

This type is used by the following types:

- {ref}`SpecTypeSpecificationStringValue`

- {ref}`SpecTypeStringAssert`

(SpecTypeStringOrStringList)=

### String or String List

A value of this type shall be of one of the following variants:

- The value may be a list. Each list element shall be a string.

- The value may be a string.

This type is used by the following types:

- {ref}`SpecTypeArticleReference`

- {ref}`SpecTypeBookReference`

- {ref}`SpecTypeBookletReference`

- {ref}`SpecTypeConferenceProceedingsReference`

- {ref}`SpecTypeDesignTargetItemType`

- {ref}`SpecTypeInBookReference`

- {ref}`SpecTypeInCollectionReference`

- {ref}`SpecTypeInConferenceProceedingsReference`

- {ref}`SpecTypeManualReference`

- {ref}`SpecTypeMastersOrPhDThesisReference`

- {ref}`SpecTypeMiscellaneousReference`

- {ref}`SpecTypeTechnicalReportReference`

(SpecTypeStringToStringMapping)=

### String to String Mapping

This set of attributes specifies a mapping from one string to another string.
Generic attributes may be specified. Each generic attribute key shall be a
string. Each generic attribute value shall be a string.

This type is used by the following types:

- {ref}`SpecTypeToolInterfaceTask`

(SpecTypeTestCaseAction)=

### Test Case Action

This set of attributes specifies a test case action. All explicit attributes
shall be specified. The explicit attributes for this type are:

action-brief
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the test case action brief description.

action-code
: The attribute value shall be a {ref}`SpecTypeCLanguageFunctionScopeFormat`.
  It shall be the test case action code.

checks
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeTestCaseCheck`.

links
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeLink`. The links should use the
  {ref}`SpecTypeRequirementValidationLinkRole` for validation tests and the
  {ref}`SpecTypeUnitTestLinkRole` for unit tests.

This type is used by the following types:

- {ref}`SpecTypeTestCaseItemType`

(SpecTypeTestCaseCheck)=

### Test Case Check

This set of attributes specifies a test case check. All explicit attributes
shall be specified. The explicit attributes for this type are:

brief
: The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
  shall be the test case check brief description.

code
: The attribute value shall be a {ref}`SpecTypeCLanguageFunctionScopeFormat`.
  It shall be the test case check code.

links
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeLink`. The links should use the
  {ref}`SpecTypeRequirementValidationLinkRole` for validation tests and the
  {ref}`SpecTypeUnitTestLinkRole` for unit tests.

This type is used by the following types:

- {ref}`SpecTypeTestCaseAction`

(SpecTypeTestConditionLinkRole)=

### Test Condition Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `test-condition`. It defines the test condition role of links. The
link source shall be a test case. The link target shall be a test condition
item.

(SpecTypeTestConditionProcedureLinkRole)=

### Test Condition Procedure Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `test-condition-procedure`. It defines the test condition procedure
role of links. The link source shall be a test condition of the section
`procedure-constraint`. The link target shall be a test procedure item.

(SpecTypeTestConditionSection)=

### Test Condition Section

The value shall be a string. It shall be the section of a test case
specification. The value `environment` selects the environmental needs, `input`
the input specifications, `interface-dependency` the interface dependencies and
`procedure-constraint` the special procedure constraints. The value shall be an
element of

- "`environment`",

- "`input`",

- "`interface-dependency`", and

- "`procedure-constraint`".

This type is used by the following types:

- {ref}`SpecTypeTestConditionItemType`

(SpecTypeTestContextMember)=

### Test Context Member

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes defines an
  action requirement test context member. All explicit attributes shall be
  specified. The explicit attributes for this type are:

  brief
  : The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
    shall be the test context member brief description.

  description
  : The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
    shall be the test context member description.

  member
  : The attribute value shall be a string. It shall be the test context member
    definition. It shall be a valid C structure member definition without a
    trailing `;`.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeRuntimeMeasurementTestItemType`

- {ref}`SpecTypeTestCaseItemType`

(SpecTypeTestHeader)=

### Test Header

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes specifies a test
  header. In case a test header is specified, then instead of a test case a
  test run function will be generated. The test run function will be declared
  in the test header target file and defined in the test source target file.
  The test run function can be used to compose test cases. The test header file
  is not automatically included in the test source file. It should be added to
  the includes or local includes of the test. All explicit attributes shall be
  specified. The explicit attributes for this type are:

  code
  : The attribute value shall be an optional string. If the value is present,
    then it shall be the test header code. The header code is placed at file
    scope after the general test declarations and before the test run function
    declaration.

  freestanding
  : The attribute value shall be a boolean. The value shall be `true`, if the
    test case is freestanding, otherwise `false`. Freestanding test cases are
    not statically registered. Instead the generated test runner uses
    {c:func}`T_case_begin` and {c:func}`T_case_end`.

  includes
  : The attribute value shall be a list of strings. It shall be a list of
    header files included by the header file via `#include <...>`.

  local-includes
  : The attribute value shall be a list of strings. It shall be a list of
    header files included by the header file via `#include "..."`.

  run-params
  : The attribute value shall be a list. Each list element shall be a
    {ref}`SpecTypeTestRunParameter`.

  target
  : The attribute value shall be a string. It shall be the path to the
    generated test header file.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeTestCaseItemType`

(SpecTypeTestRunParameter)=

### Test Run Parameter

This set of attributes specifies a parameter for the test run function. In case
this parameter is used in an {ref}`SpecTypeActionRequirementItemType` item,
then the parameter is also added as a member to the test context, see
{ref}`SpecTypeTestContextMember`. All explicit attributes shall be specified.
The explicit attributes for this type are:

description
: The attribute value shall be a {ref}`SpecTypeTextInMySTFormat`. It shall be
  the description of the parameter.

dir
: The attribute value shall be an {ref}`SpecTypeInterfaceParameterDirection`.

name
: The attribute value shall be a string. It shall be the parameter name.

specifier
: The attribute value shall be a string. It shall be the complete function
  parameter specifier. Use `${.:name}` for the parameter name, for example
  `"int ${.:name}"`.

This type is used by the following types:

- {ref}`SpecTypeTestHeader`

(SpecTypeTestSupportMethod)=

### Test Support Method

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. This set of attributes defines an
  action requirement test support method. All explicit attributes shall be
  specified. The explicit attributes for this type are:

  brief
  : The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
    shall be the test support method brief description.

  code
  : The attribute value shall be a {ref}`SpecTypeCLanguageFunctionScopeFormat`.
    It shall be the test support method code. The code may use a local variable
    `ctx` which points to the test context, see
    {ref}`SpecTypeTestContextMember`.

  description
  : The attribute value shall be an {ref}`SpecTypeOptionalTextInMySTFormat`. It
    shall be the test support method description.

- There may be no value (null).

This type is used by the following types:

- {ref}`SpecTypeActionRequirementItemType`

- {ref}`SpecTypeRuntimeMeasurementTestItemType`

- {ref}`SpecTypeRuntimePerformanceRequirementItemType`

- {ref}`SpecTypeTestCaseItemType`

(SpecTypeTestTimeoutsLinkRole)=

### Test Timeouts Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `test-timeouts`. It defines the test timeouts role of links.

(SpecTypeTestTimeoutsByBuildConfiguration)=

### Test Timeouts by Build Configuration

This set of attributes specifies for each build configuration, the test run
timeouts. Generic attributes may be specified. Each generic attribute key shall
be a string. Each generic attribute value shall be a
{ref}`SpecTypeTestTimeoutsByName`.

This type is used by the following types:

- {ref}`SpecTypeTestTimeoutsItemType`

(SpecTypeTestTimeoutsByName)=

### Test Timeouts by Name

This set of attributes specifies for each test executable name, the test run
timeout in seconds. Generic attributes may be specified. Each generic attribute
key shall be a string. Each generic attribute value shall be a list. Each list
element shall be a floating-point number.

This type is used by the following types:

- {ref}`SpecTypeTestTimeoutsByBuildConfiguration`

(SpecTypeTextInMySTFormat)=

### Text in MyST Format

The value shall be a string. It shall be a text in MyST format.

This type is used by the following types:

- {ref}`SpecTypeActionRequirementSkipReasons`

- {ref}`SpecTypeApplicationConfigurationGroupItemType`

- {ref}`SpecTypeCitationGroupItemType`

- {ref}`SpecTypeFatalErrorRequirementItemType`

- {ref}`SpecTypeGlossaryGroupItemType`

- {ref}`SpecTypeGlossaryTermItemType`

- {ref}`SpecTypeInterfaceDomainItemType`

- {ref}`SpecTypeRequirementDispositionItemType`

- {ref}`SpecTypeRequirementValidationItemType`

- {ref}`SpecTypeStatementOfCompliance`

- {ref}`SpecTypeTestCaseItemType`

- {ref}`SpecTypeTestConditionItemType`

- {ref}`SpecTypeTestProcedureItemType`

- {ref}`SpecTypeTestRunParameter`

- {ref}`SpecTypeTestSuiteItemType`

- {ref}`SpecTypeVerificationItemType`

(SpecTypeToolApplicationConfigurationDocumentationGroup)=

### Tool Application Configuration Documentation Group

This set of attributes specifies the documentation of one application
configuration group. All explicit attributes shall be specified. The explicit
attributes for this type are:

target
: The attribute value shall be a string. It shall be the target file of the
  group documentation.

uid
: The attribute value shall be an {ref}`SpecTypeUID`. It shall be the UID of
  the group item.

This type is used by the following types:

- {ref}`SpecTypeToolApplicationConfigurationTask`

(SpecTypeToolApplicationConfigurationTask)=

### Tool Application Configuration Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `appl-config`. This set of attributes specifies an application
configuration task. The task produces a Doxygen source and documentation
sources. Each kind states its own license. The following explicit attributes
are mandatory:

- `documentation-license`

- `doxygen-license`

The explicit attributes for this type are:

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which every
  produced file carries. An empty warning adds no comment block to a file.

documentation-accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which a produced documentation source accepts for a part whose license
  expression permits not the license of that source.

documentation-item-marker
: The attribute value shall be a string. It shall be the line which marks the
  documentation content of an item. A variable substitution in the context of
  the item is performed on the value. `${.:/uid}` yields the UID of the item.
  An empty line marks nothing. The default is `Generated from spec:${.:/uid}`.

documentation-license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of a produced documentation source.

doxygen-accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which the Doxygen source accepts for a part whose license expression permits
  not the license of that source.

doxygen-item-marker
: The attribute value shall be a string. It shall be the line which marks the
  Doxygen content of an item. A variable substitution in the context of the
  item is performed on the value. `${.:/uid}` yields the UID of the item. An
  empty line marks nothing. The default is `Generated from spec:${.:/uid}`.

doxygen-license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of the Doxygen source.

doxygen-target
: The attribute value shall be a string. It shall be the target file of the
  Doxygen documentation.

enabled-documentation
: The attribute value shall be a list of strings. It shall be the enabled set
  of the documentation.

enabled-source
: The attribute value shall be a list of strings. It shall be the enabled set
  of the source code.

groups
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolApplicationConfigurationDocumentationGroup`. It shall be
  the documented application configuration groups.

target-document-uid
: The attribute value shall be an {ref}`SpecTypeAbsoluteUID`. It shall be the
  UID of the reference item of the document which contains the produced
  documentation sources. An example is /ref/rtems/c-user. Links into this
  document use Sphinx labels. Links into other documents use URLs. The
  attribute has no effect on the Doxygen source.

(SpecTypeToolBuildTask)=

### Tool Build Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `build`. This set of attributes specifies a build task. The
task produces no file, so it states no license. All explicit attributes shall
be specified. The explicit attributes for this type are:

arch
: The attribute value shall be a string. It shall be the architecture of the
  build.

base-directory-map
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolValidationBaseDirectoryMap`. It shall map a source
  directory to a target directory.

bsp
: The attribute value shall be a string. It shall be the board support package
  of the build.

build-uids
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeUID`. It shall be the UIDs of the build items.

enabled-set
: The attribute value shall be a list of strings. It shall be the enabled set
  of the build.

(SpecTypeToolDoxygenGlossaryTask)=

### Tool Doxygen Glossary Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `doxygen-glossary`. This set of attributes specifies a Doxygen
glossary task. The task produces a Doxygen source with a page which defines the
terms of glossary groups in a definition list. The following explicit
attributes are mandatory:

- `groups`

- `license`

- `page-name`

- `page-title`

- `target`

The explicit attributes for this type are:

accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which the produced file accepts for a part whose license expression permits
  not the license of the file.

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which the
  produced file carries. An empty warning adds no comment block to the file.

file-ingroups
: The attribute value shall be a list of strings. It shall be the Doxygen
  groups which the file block of the produced file names in an `@ingroup`
  command.

groups
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeUID`. It shall be the glossary groups whose terms the page
  defines. The terms of a group include the terms of the groups which refine
  it.

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of the produced file.

page-name
: The attribute value shall be a string. It shall be the name of the Doxygen
  page. The name prefixes the anchor of each term.

page-title
: The attribute value shall be a string. It shall be the title of the Doxygen
  page.

target
: The attribute value shall be a string. It shall be the path of the produced
  Doxygen source.

(SpecTypeToolGlossaryDocument)=

### Tool Glossary Document

This set of attributes specifies the glossary of one document. Only the
`target` attribute is mandatory. The explicit attributes for this type are:

header
: The attribute value shall be a string. It shall be the header of the document
  glossary.

md-source-paths
: The attribute value shall be a list of strings. It shall be the paths of the
  Markdown sources which the glossary covers.

rest-source-paths
: The attribute value shall be a list of strings. It shall be the paths of the
  reST sources which the glossary covers.

target
: The attribute value shall be a string. It shall be the target file of the
  document glossary.

This type is used by the following types:

- {ref}`SpecTypeToolGlossaryTask`

(SpecTypeToolGlossaryTask)=

### Tool Glossary Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `glossary`. This set of attributes specifies a glossary task.
The following explicit attributes are mandatory:

- `license`

- `project-groups`

The explicit attributes for this type are:

accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which the produced files accept for a part whose license expression permits
  not the license.

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which every
  produced file carries. An empty warning adds no comment block to a file.

documents
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolGlossaryDocument`. It shall be the document glossaries.

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of the produced files.

project-groups
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeUID`. It shall be the UIDs of the glossary group items of the
  project.

project-header
: The attribute value shall be a string. It shall be the header of the project
  glossary.

project-target
: The attribute value shall be an optional string. If the value is present,
  then it shall be the target file of the project glossary.

(SpecTypeToolInlineItem)=

### Tool Inline Item

This set of attributes specifies an item which the configuration adds to the
item cache. An example is a package item which a tree refers to and which only
a package build provides. All explicit attributes shall be specified. The
explicit attributes for this type are:

data
: The attribute value shall be a {ref}`SpecTypeToolInlineItemData`. It shall be
  the attributes of the item.

uid
: The attribute value shall be an {ref}`SpecTypeAbsoluteUID`. It shall be the
  UID of the item.

This type is used by the following types:

- {ref}`SpecTypeToolConfigurationItemType`

(SpecTypeToolInlineItemData)=

### Tool Inline Item Data

This set of attributes specifies the attributes of an inline item. Generic
attributes may be specified. Each generic attribute key shall be a
{ref}`SpecTypeName`. The attribute value may have any type. The generic
attributes are the attributes of the inline item.

This type is used by the following types:

- {ref}`SpecTypeToolInlineItem`

(SpecTypeToolInterfaceDocumentationGroup)=

### Tool Interface Documentation Group

This set of attributes specifies the documentation of one interface group. All
explicit attributes shall be specified. The explicit attributes for this type
are:

directives-target
: The attribute value shall be a string. It shall be the target file of the
  directive documentation.

group
: The attribute value shall be an {ref}`SpecTypeUID`. It shall be the UID of
  the interface group item.

introduction-target
: The attribute value shall be a string. It shall be the target file of the
  introduction.

This type is used by the following types:

- {ref}`SpecTypeToolInterfaceDocumentationTask`

(SpecTypeToolInterfaceDocumentationTask)=

### Tool Interface Documentation Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `interface-documentation`. This set of attributes specifies an
interface documentation task. Only the `license` attribute is mandatory. The
explicit attributes for this type are:

accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which a produced file accepts for a part whose license expression permits not
  the license of the file.

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which every
  produced file carries. An empty warning adds no comment block to a file.

enabled
: The attribute value shall be a list of strings. It shall be the enabled set
  of the documentation.

groups
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolInterfaceDocumentationGroup`. It shall be the documented
  interface groups.

item-marker
: The attribute value shall be a string. It shall be the line which marks the
  documentation content of an item. A variable substitution in the context of
  the item is performed on the value. `${.:/uid}` yields the UID of the item.
  An empty line marks nothing. The default is `Generated from spec:${.:/uid}`.

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of a produced file.

target-document-uid
: The attribute value shall be an {ref}`SpecTypeAbsoluteUID`. It shall be the
  UID of the reference item of the document which contains the produced
  documentation sources. An example is /ref/rtems/c-user. Links into this
  document use Sphinx labels. Links into other documents use URLs.

types
: The attribute value shall be a
  {ref}`SpecTypeToolInterfaceDocumentationTypes`. It shall be the documentation
  of the interface types.

(SpecTypeToolInterfaceDocumentationTypes)=

### Tool Interface Documentation Types

This set of attributes specifies the documentation of the interface types. All
explicit attributes shall be specified. The explicit attributes for this type
are:

domains
: The attribute value shall be a list of strings. It shall be the names of the
  documented interface domains.

groups
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeUID`. It shall be the UIDs of the documented interface group
  items.

target
: The attribute value shall be a string. It shall be the target file of the
  type documentation.

This type is used by the following types:

- {ref}`SpecTypeToolInterfaceDocumentationTask`

(SpecTypeToolInterfaceTask)=

### Tool Interface Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `interface`. This set of attributes specifies an interface
generation task. The following explicit attributes are mandatory:

- `license`

- `option-expressions`

The explicit attributes for this type are:

accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which a produced file accepts for a part whose license expression permits not
  the license of the file.

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which every
  produced file carries. An empty warning adds no comment block to a file.

domains
: The attribute value shall be a {ref}`SpecTypeStringToStringMapping`. It shall
  map a domain name to the directory of the domain.

enabled
: The attribute value shall be a list of strings. It shall be the enabled set
  of the interface generation.

item-level-interfaces
: The attribute value shall be a list. Each list element shall be an
  {ref}`SpecTypeUID`. It shall be the UIDs of the interface items which produce
  a file of their own.

item-marker
: The attribute value shall be a string. It shall be the line which marks the C
  content of an item. A variable substitution in the context of the item is
  performed on the value. `${.:/uid}` yields the UID of the item. An empty line
  marks nothing. The default is `Generated from spec:${.:/uid}`.

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of a produced file which no rule of `license-by-target`
  matches.

license-by-target
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolTargetLicense`. It shall be the rules which state the
  license of a header file. A pattern matches the `path` attribute of the
  header file item.

option-expressions
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolOptionExpression`.

register-bit-macros
: The attribute value shall be an {ref}`SpecTypeUID`. It shall be the UID of
  the interface item which defines the `BIT()` and `GENMASK()` macros. A header
  file which hosts a register block in the `zephyr` style includes the header
  file of this item. The default is `/zephyr/kernel/sys-util/if/genmask`.

style
: The attribute value shall be an {ref}`SpecTypeInterfaceHeaderFileStyle`. It
  shall be the style of the produced header files. The default is `default`.
  The `style` of a {ref}`SpecTypeRegisterBlockHostRole` link selects the style
  of a hosted register block.

(SpecTypeToolItemCache)=

### Tool Item Cache

This set of attributes specifies the item cache of a configuration. A
configuration which states no path states an empty item cache. None of the
explicit attributes is mandatory, they are all optional. The explicit
attributes for this type are:

cache-directory
: The attribute value shall be a string. It shall be the directory of the item
  cache.

enabled-set
: The attribute value shall be a list of strings. It shall be the enabled set
  of the item cache.

initialize-links
: The attribute value shall be a boolean. It shall be true, if the item cache
  initializes the links of the items, otherwise it shall be false.

paths
: The attribute value shall be a {ref}`SpecTypeToolItemCachePaths`. It shall be
  the specification item directories. A dictionary maps a directory to the UID
  prefix of the items which it holds.

permissive-type-errors
: The attribute value shall be a boolean. It shall be true, if a type error is
  a warning, otherwise it shall be false.

resolve-proxies
: The attribute value shall be a boolean. It shall be true, if the item cache
  resolves the proxy items, otherwise it shall be false.

spec-type-root-uid
: The attribute value shall be an optional string. If the value is present,
  then it shall be the UID of the root specification type item.

This type is used by the following types:

- {ref}`SpecTypeToolConfigurationItemType`

(SpecTypeToolItemCachePaths)=

### Tool Item Cache Paths

A value of this type shall be of one of the following variants:

- The value may be a set of attributes. A dictionary maps a specification item
  directory to the UID prefix of the items which it holds. Generic attributes
  may be specified. Each generic attribute key shall be a string. Each generic
  attribute value shall be a string.

- The value may be a list. Each list element shall be a string. A list gives
  the specification item directories. The items of a directory take the UID
  prefix which their path gives.

This type is used by the following types:

- {ref}`SpecTypeToolItemCache`

(SpecTypeToolOptionExpression)=

### Tool Option Expression

This set of attributes specifies how a guard tests an option. All explicit
attributes shall be specified. The explicit attributes for this type are:

expression
: The attribute value shall be a string. It shall be the C preprocessor
  expression which tests an option of a matching name. A variable substitution
  in the context of the item of the guarded content is performed on the value.
  `${.:/option-name}` yields the name of the option.
  `${.:/option-group:<group>}` yields a group of the match, where `<group>` is
  the number or the name of the group.

pattern
: The attribute value shall be a string. It shall be a Python regular
  expression which matches the whole name of an option.

This type is used by the following types:

- {ref}`SpecTypeToolInterfaceTask`

- {ref}`SpecTypeToolValidationTask`

(SpecTypeToolSpecificationDocumentationTask)=

### Tool Specification Documentation Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `spec-documentation`. This set of attributes specifies a
specification documentation task. The following explicit attributes are
mandatory:

- `license`

- `target`

The explicit attributes for this type are:

accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which the produced file accepts for a part whose license expression permits
  not the license.

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which the
  produced file carries. An empty warning adds no comment block to a file.

hierarchy-subsection-name
: The attribute value shall be a string. It shall be the name of the hierarchy
  subsection.

hierarchy-text
: The attribute value shall be a string. It shall be the text which introduces
  the hierarchy.

ignore
: The attribute value shall be a string. It shall be a regular expression. The
  documentation leaves out a type whose name it matches.

item-types-subsection-name
: The attribute value shall be a string. It shall be the name of the item types
  subsection.

label-prefix
: The attribute value shall be a string. It shall be the prefix of the labels
  of the documented types.

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of the produced file.

root-type-uid
: The attribute value shall be a string. It shall be the UID of the root
  specification type item.

section-label-prefix
: The attribute value shall be a string. It shall be the prefix of the labels
  of the sections.

section-name
: The attribute value shall be a string. It shall be the name of the section.

target
: The attribute value shall be a string. It shall be the target file of the
  documentation.

value-types-subsection-name
: The attribute value shall be a string. It shall be the name of the value
  types subsection.

(SpecTypeToolSpecificationVerificationTask)=

### Tool Specification Verification Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `spec-verification`. This set of attributes specifies a
specification verification task. All explicit attributes shall be specified.
The explicit attributes for this type are:

root-type
: The attribute value shall be a string. It shall be the UID of the root
  specification type item.

(SpecTypeToolTargetLicense)=

### Tool Target License

This set of attributes states the license of the produced files whose path
matches a pattern. All explicit attributes shall be specified. The explicit
attributes for this type are:

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of a produced file whose path matches the pattern.

pattern
: The attribute value shall be a string. It shall be a Python regular
  expression which matches the whole path of a produced file.

This type is used by the following types:

- {ref}`SpecTypeToolInterfaceTask`

(SpecTypeToolTask)=

### Tool Task

This set of attributes specifies a task of a tool. The configuration carries a
list of tasks. A tool performs every task of its type. The following explicit
attributes are mandatory:

- `task-name`

- `task-type`

The explicit attributes for this type are:

params
: The attribute value may have any type. If the value is present, then it shall
  be the parameters of the task. A task uses them as substitution variables.

task-name
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the name of
  the task. The name shall be unique within the configuration. The messages of
  a tool use it to name the task.

task-type
: The attribute value shall be a {ref}`SpecTypeName`. It shall be the type of
  the task. This attribute is used for type refinements.

This type is refined by the following types:

- {ref}`SpecTypeToolApplicationConfigurationTask`

- {ref}`SpecTypeToolBuildTask`

- {ref}`SpecTypeToolDoxygenGlossaryTask`

- {ref}`SpecTypeToolGlossaryTask`

- {ref}`SpecTypeToolInterfaceDocumentationTask`

- {ref}`SpecTypeToolInterfaceTask`

- {ref}`SpecTypeToolSpecificationDocumentationTask`

- {ref}`SpecTypeToolSpecificationVerificationTask`

- {ref}`SpecTypeToolValidationTask`

This type is used by the following types:

- {ref}`SpecTypeToolConfigurationItemType`

(SpecTypeToolValidationBaseDirectoryMap)=

### Tool Validation Base Directory Map

This set of attributes maps a source directory to a target directory. All
explicit attributes shall be specified. The explicit attributes for this type
are:

source
: The attribute value shall be a string. It shall be the source directory.

target
: The attribute value shall be a string. It shall be the target directory.

This type is used by the following types:

- {ref}`SpecTypeToolBuildTask`

- {ref}`SpecTypeToolValidationTask`

(SpecTypeToolValidationTask)=

### Tool Validation Task

This type refines the {ref}`SpecTypeToolTask` through the `task-type` attribute
if the value is `validation`. This set of attributes specifies a validation
test generation task. The following explicit attributes are mandatory:

- `license`

- `option-expressions`

The explicit attributes for this type are:

accepted-licenses
: The attribute value shall be a list of strings. It shall be the licenses
  which a produced file accepts for a part whose license expression permits not
  the license of the file.

automatically-generated-warning
: The attribute value shall be a string. It shall be the warning which every
  produced file carries. An empty warning adds no comment block to a file.

base-directory-map
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolValidationBaseDirectoryMap`. It shall map a source
  directory to a target directory.

license
: The attribute value shall be a {ref}`SpecTypeSPDXLicenseIdentifier`. It shall
  be the license of a produced file.

option-expressions
: The attribute value shall be a list. Each list element shall be a
  {ref}`SpecTypeToolOptionExpression`.

(SpecTypeUID)=

### UID

The value shall be a string. It shall be a valid absolute or relative item UID.

This type is used by the following types:

- {ref}`SpecTypeLink`

- {ref}`SpecTypeToolApplicationConfigurationDocumentationGroup`

- {ref}`SpecTypeToolBuildTask`

- {ref}`SpecTypeToolDoxygenGlossaryTask`

- {ref}`SpecTypeToolGlossaryTask`

- {ref}`SpecTypeToolInterfaceDocumentationGroup`

- {ref}`SpecTypeToolInterfaceDocumentationTypes`

- {ref}`SpecTypeToolInterfaceTask`

(SpecTypeUnitTestLinkRole)=

### Unit Test Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `unit-test`. It defines the unit test role of links. For unit tests
the link target should be the {ref}`SpecTypeInterfaceDomainItemType` containing
the software unit. All explicit attributes shall be specified. The explicit
attributes for this type are:

name
: The attribute value shall be a string. It shall be the name of the tested
  software unit.

(SpecTypeVerificationLinkRole)=

### Verification Link Role

This type refines the following types:

- {ref}`SpecTypeLink` through the `role` attribute if the value is
  `verification`

- {ref}`SpecTypeLink` through the `role` attribute if the value is
  `verification-by`

It defines the verification role of links. The `verification` role is intended
for links from a {ref}`SpecTypeVerificationItemType` item to a verified item.
The `verification-by` role is intended for links from a verified item to a
{ref}`SpecTypeVerificationItemType` item.

(SpecTypeVerificationMemberLinkRole)=

### Verification Member Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `verification-member`. It defines the verification member role of
links. Links of this role shall reference {ref}`SpecTypeDesignTargetItemType`
or {ref}`SpecTypeVerificationGroup` items.

(SpecTypeVerificationProviderLinkRole)=

### Verification Provider Link Role

This type refines the {ref}`SpecTypeLink` through the `role` attribute if the
value is `verification-provider`. It defines the verification provider role of
links. Links of this role shall reference {ref}`SpecTypeVerificationItemType`
or {ref}`SpecTypeVerificationGroup` items.
