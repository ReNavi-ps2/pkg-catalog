# ReNavi PKG Catalog

A package catalog channel for **ReNavi** (the reworked PlayStation BB Navigator for PS2).
This repository is a static GitHub Pages site: the navigator opens

    https://renavi-ps2.github.io/pkg-catalog/pkgmenu.xml

from **Online Channels → PKG Catalog**. Pick a package, press Enter, and the navigator's own
installer downloads the `.pkg` file and installs it into a new partition on the PS2 hard disk.
The installed program then appears in the Game Collection.

## Contents

| Path | What it is |
|---|---|
| `pkgmenu.xml` | Channel page: list of packages (`RESOURCE version="1.1"`) |
| `pkgmenu.amx` | Menu script (Small 2.1.0, compiled AMX) |
| `img/` | Package pictures and the default download thumbnail |
| `pkg/` | Package files (`TRYDLCont` + `DAR`, plain payload) |

## Packages

| Package | Version | Partition | License | Source |
|---|---|---|---|---|
| wLaunchELF R3Z (`pkg/LAUNCHELF.pkg`) | 4.80 | `PP.LAUNCHELF.LOCAL.WLER3Z`, 8 MB | AFL-2.0 (from [wLaunchELF](https://github.com/ps2homebrew/wLaunchELF)) | [saildot4k/wLaunchELF_R3Z](https://github.com/saildot4k/wLaunchELF_R3Z), release asset `WLE-R3Z.ELF`, unmodified |

wLaunchELF R3Z is by R3Z3N (saildot4k), pcm720, El Isra and the uLaunchELF/wLaunchELF
contributors. The package also carries the release's own icons (`list.ico`, `del.ico` from
`APP_WLE-R3Z.psu`) and a `SOURCE.TXT` with the source link; the picture in `img/` is the
texture of the same icon.

The other entries of the list are shown as "Package not available yet". They are the trial and
online games of the original PlayStation BB service. Their packages, pictures and textures are
Sony and publisher content, and this repository does not host them.

## Adding a package

Only software that may be redistributed belongs here (free software or homebrew with a license
that allows it). The catalog is generated from the ReNavi source tree, not edited by hand:

1. Put the partition contents into a folder (the program's ELF in the root; optional `list.ico`,
   `del.ico`, `icon.sys`, `res/info.sys`) and build the package:

       python3 tools/pkgstore/make_pkg.py SRC channels/pkgstore/pkg/<ID>.pkg \
           --title "Title" --title-id <ID> --partition PP.<ID>.<MAKER>.<NAME> \
           --boot PROGRAM.ELF --size 8 --cover cover.png --publisher "Author"

   `--size` is the partition size in MB (8, 16, 32, 64, 128 … 32768). Sizes below 128 MB need
   the ReNavi navigator (patched `bn` and `pfsd`). The script prints `inst_size`, `pat_size` and
   `pat_name` for the catalog.
2. Add an item to `tools/pkgstore/catalog.json` with `"public": true`, `title`, `name`,
   `publisher`, `desc`, `image`, `inst_size`, `pat_size` and `pat_name`.
3. Rebuild this site and check it:

       python3 tools/pkgstore/build_pkgstore.py --public --out release/github/pkg-catalog
       python3 tools/pkgstore/test_pkgmenu.py

4. Commit the changed files. Every file must be smaller than 100 MB (GitHub limit); the build
   stops if a package is larger.

Links inside `pkgmenu.xml` are relative, so the site also works from any other web server or
mirror. The console reaches HTTPS sites through ReNavi's `bnproxy` (TLS 1.2 with SNI).

## License

The catalog page and menu script are part of ReNavi and are licensed under the GNU General
Public License v3.0 (`LICENSE`). Each package keeps the license of its program, listed in the
table above.
