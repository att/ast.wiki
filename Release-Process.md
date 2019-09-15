This document contains process for releasing new versions of ksh:

1. Bump version number in [meson_options.txt](https://github.com/att/ast/blob/e28de08e302e45477d32c489199f978da1e0d0b8/meson_options.txt#L35) and commit.

2. Run `scripts/upload-release.sh`.

3. Upload the tarballs created in previous step to GitHub.

4. Drop an e-mail on mailing list about the new release and inform downstream maintainers about it. Here is the list of downstream maintainers:

```
floppym@gentoo.org
mls@suse.com
Boyuan Yang <byang@debian.org>
"eric desrochers" <eric.desrochers@canonical.com>
cy@FreeBSD.org
eschwartz@archlinux.org
smelror@gmail.com
ryandesign@macports.org
```