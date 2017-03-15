**TABLE OF CONTENTS**
* [1. About this Document](#about)
* [2. Libraries](#libraries)
* [3. Manual Review](#manrev)
 * [3a.   Source](#source)
 * [3b.   Documentation](#docs)
 * [3c.   Data](#data)
* [4. Automated Review](#autorev)
* [5. Copyright Holders](#copyhold)
* [6. Further Issues](#further-issues)

# <a name="about"></a>1. About this Document

NOTE: This document is based on similar review process for PyWPS project https://github.com/geopython/pywps/wiki/ProjectProvenanceReview/ and should be used for our inspiration in Melown.

This is the Generic "Melown project" code provenance review, covering issues raised for each file
in "Melown project", (not only) during the OSGeo Incubation process. The goal here is to check the file headers (fill them in if
needed) and confirm that the information is correct.  The associated ticket is [#NONE YET](../issues/NONE YET).

# <a name="libraries"></a>2. Libraries

|Library|Licence|Compatible?|Included in core?|Issue(s)?|Ok?|Comments |
|---|---|---|---|---|---|---|
|GDAL 1.10.1|MIT|yes|no||||


# <a name="manrev"></a>3. Manual Review

## Overview

This review is based on the "Melown project" stable branch ADD_BRANCH_HERE.

A typical header can be found in ...

## <a name="source"></a>3a. Source Code

List of all source files should follow here along with their status:

|File|Licence|Copyright Holder|Licenced?|Issue(s)?|Ok?|Comments|
|---|---|---|---|---|---|---|
|[file](link_to_file)| LICENSE | Melown Technologies SE| yes | no | yes ||


## <a name="docs"></a>3b. Documentation

Documentation is expected to be under a license such as Creative Commons by Attribution:

- Docs are in SOURCE
- licensed under a Creative Commons Attribution 4.0 International License.

## <a name="data"></a>3c. Data

No data is included as part of the source code.

# <a name="autorev"></a>4. Automated Review

The manual review should be backed up with an automated QA check.

**Searches Used**
```bash
# find all code files
find . -type f -name "*.py"
# find all code files that do not have copyright assigned
find . -name "*.py" | xargs egrep -L -i -H '(.+)Copyright \(c\) '
# find all code files with potential code snippets lifted from elsewhere
find . -type f -name "*.py" | xargs egrep "\#.*http"
```

# <a name="copyhold"></a>5. Copyright Holders / Committers

This is a list compiled through the Provenance Review, of all copyright holders listed in the source files.
This list is of essentially everyone who would need to agree to relicense the project.

A list of contributors can be found in .....

# <a name="further-issues"></a>6. Further Issues

None at this time.
