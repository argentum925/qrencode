# qrencode source archive

This repository holds one unmodified source archive that the [argentum](https://github.com/argentum925/argentum) build downloads: `qrencode-4.1.1.tar.gz`, the release archive of libqrencode 4.1.1. argentum's wallet uses the library to draw QR codes.

It is here because the archive's original address, `https://fukuchi.org/works/qrencode/`, no longer serves the file.

## Download

The archive is attached to the [v4.1.1 release](https://github.com/argentum925/qrencode/releases/tag/v4.1.1).

SHA256:

```
da448ed4f52aba6bcb0cd48cac0dd51b8692bccc4cd127431402fca6f8171e8e  qrencode-4.1.1.tar.gz
```

The argentum build checks this value before it uses the file. To check it yourself, save the line above as `SHA256SUMS` next to the archive and run `sha256sum -c SHA256SUMS`.

Use the attached `qrencode-4.1.1.tar.gz`. The "Source code" archives that GitHub adds to each release are copies of this repository, not libqrencode.

## Author and license

libqrencode is written by Kentaro Fukuchi and is licensed under the GNU Lesser General Public License, version 2.1 or any later version. The license text is in [COPYING](COPYING). argentum did not write libqrencode and does not develop it here.

Development of libqrencode takes place at <https://github.com/fukuchi/libqrencode>. Report problems with the library there, and problems with argentum in the [argentum issue tracker](https://github.com/argentum925/argentum/issues).
