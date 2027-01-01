<p align="center"><img src="https://raw.githubusercontent.com/go-desktop/brand/main/social/go-desktop.png" alt="go-desktop" width="720"></p>

# go-desktop

**A map of one pure-Go ecosystem — 337 organisations, 927 public code repositories, no C anywhere.**

This organisation holds the index — and the tool that generates it, so that no
number on any of these pages is typed by hand — and the thin cross-OS desktop-session
facades over the per-OS organisations (go-macos, go-freedesktop, go-mswin), such as
[`sessionwatch`](https://github.com/go-desktop/sessionwatch).

Every library in the map is written in Go and compiled with `CGO_ENABLED=0`. That
is not a stylistic preference: it is what makes one binary cross-compile to six
architectures, run inside a browser as WebAssembly, and boot on bare metal without
a libc. Where a good pure-Go library already exists it is used rather than
rewritten; where the only option was a C library behind cgo, the capability was
rebuilt.

The ecosystem is split into **one organisation per domain and one repository per
capability**, so a program that needs an ext4 reader takes an ext4 reader and not a
storage framework.

🌐 **[go-desktop.github.io](https://go-desktop.github.io/)** — the same map, browsable · 📚 **[Documentation](https://go-desktop.github.io/docs/)** — with a [capability lookup](https://go-desktop.github.io/docs/latest/finding/): what you need, and the module that already does it.

## What every repository is held to

| | |
| --- | --- |
| **`CGO_ENABLED=0`** | No cgo, and no shelling out to a command-line tool in place of a library. A dependency is a Go module or it is written. |
| **Six 64-bit targets** | amd64, arm64, riscv64, loong64, ppc64le, s390x — native where runners exist, under qemu-user otherwise. s390x is big-endian, which keeps every on-disk and on-wire encoding honest. |
| **100% statement coverage** | A CI gate, error branches included. A skipped test is not a passing one: jobs fail when a toolchain is missing rather than turning green quietly. |
| **Measured, not asserted** | Performance claims come with a benchmark against the reference implementation; format claims come with a byte comparison against it. Decoders are fuzzed. |
| **One landing, one docs site** | A Hugo landing at `<org>.github.io` and versioned MkDocs Material docs at `<org>.github.io/docs/`, same brand, light/dark/system theme toggle. |
| **BSD-3-Clause** | Every repository, every organisation. |

## Desktop & widgets

One widget toolkit, every surface it paints on, and the platform plumbing a real desktop needs.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-gtk`](https://github.com/go-gtk) | 1 | GTK4 driven from pure Go over purego, CGO=0 — the Linux native-toolkit bridge for go-widgets, sibling of go-macos/objc. |
| [`go-widgets`](https://github.com/go-widgets) | 28 | The widget toolkit and every surface it paints on: the painter seam, MVVM, a declarative skin engine, a terminal back-end, a native window on X11, Wayland, Cocoa and Win32, application lifecycle with a system tray, a real Android APK, and a desktop shell. |
| [`go-freedesktop`](https://github.com/go-freedesktop) | 12 | freedesktop.org integration — .desktop entries, icon themes, shared MIME info, application associations, the menu tree, desktop notifications and Secret Service — over an owned X11 protocol core that also serves screen capture and the toolkit's window back-end. |
| [`go-icons`](https://github.com/go-icons) | 7 | Icon and logo packs as embedded pure-Go SVG data — Simple Icons brand marks, Devicon, Material and Seti file types, vscode-icons, and Iconoir. One repository per pack, so a program embeds the set it draws and not the other five; the drawing itself is go-gfx's `svg` package. |
| [`go-appdirs`](https://github.com/go-appdirs) | 1 | Where a file belongs on the host: the durable per-user directory a program should write to, chosen per platform, for artefacts that must outlive a run and must never land inside a repository. |
| [`go-thumbnail`](https://github.com/go-thumbnail) | 1 | The freedesktop Thumbnail Managing Standard cache. |
| [`go-keyring`](https://github.com/go-keyring) | 1 | One secret store over macOS Keychain, Windows Credential Manager and Linux Secret Service — no cgo, no CLI exec. |
| [`go-macos`](https://github.com/go-macos) | 39 | The macOS foundation, all of it CGO-free through purego: the shared Objective-C runtime bridge, real AppKit controls embedded in a Go-painted window, Keychain and Touch ID, notifications and menu-bar items, accessibility, global hotkeys, login items and launch agents, IOKit HID, DiskArbitration, hardware audio and video decode, ScreenCaptureKit capture, and virtual displays the desktop extends onto. |
| [`go-mswin`](https://github.com/go-mswin) | 10 | The Windows foundation: Win32 bindings and WinRT interop on combase — peer of go-macos/objc — plus what is built on them: DXGI Desktop Duplication and GDI screen capture, Direct3D 11 compute, Windows Hello and security keys as authentication factors, session and power events, and Windows services. Beside them, a registry hive reader that can edit a value in place. |
| [`wasmdesk`](https://github.com/wasmdesk) | 7 | A desktop in the browser — a Wayland-inspired compositor and window manager, a dock, a login portal, OCI app packaging and a coreutils suite. |
| [`go-gnulinux`](https://github.com/go-gnulinux) | 2 | Linux's system interfaces in pure Go: hidraw and the authentication factors built on it — the Linux third of the platform layer, beside go-macos and go-mswin. |
| [`go-openbsd`](https://github.com/go-openbsd) | 1 | OpenBSD's kernel interfaces in pure Go, over ioctl and the route socket: network interfaces, addresses and routes, pf anchors, and the peers of a WireGuard interface. |
| [`go-authn`](https://github.com/go-authn) | 31 | Who somebody is, and what proves it — a federation's worth of identity in pure Go with no cgo: one directory model over a database, a file or LDAP, and the LDAP server that publishes it; Kerberos both ways, issuing tickets from that directory and accepting them where gokrb5 will not build; SAML as a service provider in RENATER or eduGAIN, and an OIDC provider in front of such a federation; the relying-party and token-verification halves of OpenID Connect; SSH user certificates on the GÉANT/EuroHPC CA profile with revocation lists distributed signed and expiring, beside X.509 CRLs; ACME and on-disk sources for a daemon's own TLS certificate; and the factors a policy asks for — a security key over FIDO CTAP, TOTP, WireGuard keys — with the rule that decides whether enough of them answered. |
| [`go-aiquota`](https://github.com/go-aiquota) | 5 | A menu-bar application on the toolkit: AI usage quotas across several accounts, read through one go-plugin contract with a plugin per provider. |
| [`go-aosp`](https://github.com/go-aosp) | 1 | The Android side of the platform layer: what a Java host hands a CGO-free Go payload — DNS servers, HOME, TMPDIR, XDG_CACHE_HOME — so a Go binary inside an APK finds its directories the way it finds them on a desktop. |

## Graphics, images & media

The 2D socle everything above draws through, and the pixels and frames it moves.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-gfx`](https://github.com/go-gfx) | 7 | The shared 2D socle: an anti-aliased vector rasteriser, a raster surface, colour, geometry, resampling, and SVG to bitmap. |
| [`go-images`](https://github.com/go-images) | 10 | Image processing at scikit-image scope, plus the decoders the standard library does not have or does differently: Photoshop PSD composites, and forks of image/gif, image/jpeg and image/png that upsample four-component chroma the way libjpeg does and can report what a truncated stream did decode, so a half-arrived picture still shows. And one that is not processing at all: depth from a single photograph, and the second eye synthesised from it. |
| [`go-avkit`](https://github.com/go-avkit) | 12 | An audio/video toolkit: MP4/ISO-BMFF, Matroska/WebM and MPEG-TS onto one model, demuxed and muxed — and under it the bitstreams themselves, H.264 and H.265 read down to clause 8.2's picture order counts, VP8 and VP9, over the primitives they share rather than once per codec: RBSP and Exp-Golomb bit reading, NAL framing, and the boolean arithmetic decoder VP8 and VP9 have in common. |
| [`go-streamkit`](https://github.com/go-streamkit) | 1 | Site-agnostic transport for streaming media: a retrying, rate-limited HTTP client, an HLS parser and an MPEG-DASH manifest reader. |
| [`go-extractors`](https://github.com/go-extractors) | 1 | A plugin framework for media extractors — standalone plugin executables answer what is at a URL and what can be downloaded from it. |
| [`go-xrkit`](https://github.com/go-xrkit) | 5 | XR glasses: head orientation, stereo frame packing, flat, equirectangular and fisheye projection, a 360° screen ribbon, a graded catalogue of what each headset can show — plus a player, a virtual desktop on the ribbon, and Android capture. |
| [`go-viture`](https://github.com/go-viture) | 2 | The VITURE headsets go-xrkit drives: the Beast and the Luma Ultra, spoken to directly with no vendor library. |
| [`go-xreal`](https://github.com/go-xreal) | 1 | The XREAL Air family's USB packet protocol, the other half of what go-xrkit reads head orientation from. |
| [`go-videodsp`](https://github.com/go-videodsp) | 2 | Planar YUV to RGBA, the conversion every video decoder in the map ends with, kept in one place rather than once per codec. |
| [`go-perceptual`](https://github.com/go-perceptual) | 6 | Perceptual hashing, whatever the medium: the PDQ image hash with all eight dihedral variants from one transform, the TMK+PDQF video signature, Chromaprint's chroma features for audio ported stage by stage against the reference's own unit tests, the decode plumbing that feeds them, one CLI over all three, and a duplicate finder that reports and never deletes. |

## Documents, typesetting & fonts

Turning a document into pages: fonts, breaking, shaping, TeX, PDF, and one rich-document model.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-tex`](https://github.com/go-tex) | 6 | A TeX engine — mouth and gullet, math mode to SVG, a PDF-figure rasteriser, and a fetcher that gets a document the class files it asks for without redistributing any. |
| [`go-typeset`](https://github.com/go-typeset) | 3 | The typesetting algorithms on their own, with no TeX vocabulary in the API: Knuth-Plass line breaking, Liang hyphenation, the Unicode bidirectional algorithm. |
| [`go-opentype`](https://github.com/go-opentype) | 3 | The font format: TrueType/OpenType parsing and anti-aliased rasterisation, a HarfBuzz-lite complex-text shaper, and legible fonts ready to import. |
| [`go-synctex`](https://github.com/go-synctex) | 1 | TeX's SyncTeX — the source-to-PDF correspondence, both ways. |
| [`go-pdfkit`](https://github.com/go-pdfkit) | 17 | The PDF stack, both directions: a 1.7 writer with TrueType and CFF subsetting, a reader and renderer, AcroForm and XFA form fields, text and structure extraction, a conformance suite judged against poppler, and a co-editable reader application built on all of it. |
| [`go-docutils`](https://github.com/go-docutils) | 2 | reStructuredText both ways: docutils' core in pure Go — the parser and the doctree the LaTeX and PDF path is built on — and an extractor that renders a Go package's own API documentation as reST to feed it. |
| [`go-richdoc`](https://github.com/go-richdoc) | 12 | One rich-document model, and everything that reads or writes it. Both directions for the markup people edit — Markdown, LaTeX, reStructuredText — and one direction for the formats people are handed: HTML and XHTML, EPUB 2 and 3, Kindle MOBI, FictionBook 2, RFC 5322 mail with its MIME parts, and CSV, JSON, XML or plain text. A format is added by writing one reader against that model, not by writing a converter to each of the others. |
| [`go-odf`](https://github.com/go-odf) | 1 | OpenDocument Text, in and out of the richdoc model. |
| [`go-rtf`](https://github.com/go-rtf) | 1 | RTF, in and out of the richdoc model. |
| [`go-ooxml`](https://github.com/go-ooxml) | 2 | Word, Excel and PowerPoint into the richdoc model: one container — the Open Packaging Conventions, kept separate because docx, xlsx and pptx all sit on it — and three vocabularies above it. |
| [`go-slides`](https://github.com/go-slides) | 3 | Marp-compatible slide decks, with Go template interpolation and slide kinds, and the VS Code extension that previews and exports them. |

## Markup, templating & text

Reading and writing the formats documents arrive in, and the engines that scan them.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-commonmark`](https://github.com/go-commonmark) | 1 | Strict CommonMark 0.31.2 to HTML — all 652 spec examples. |
| [`go-kramdown`](https://github.com/go-kramdown) | 1 | kramdown-flavoured Markdown, as Jekyll uses it. |
| [`go-nokogiri`](https://github.com/go-nokogiri) | 1 | HTML and XML: parse, query, mutate, serialise. |
| [`go-xslt`](https://github.com/go-xslt) | 1 | XSLT transformation. |
| [`go-scss`](https://github.com/go-scss) | 1 | A Sass/SCSS compiler with Dart-Sass-compatible output — the engine behind the Ruby sass gem. |
| [`go-mustache`](https://github.com/go-mustache) | 1 | Logic-less Mustache templating, spec-faithful. |
| [`go-liquid`](https://github.com/go-liquid) | 1 | Shopify's Liquid template engine, gem-faithful. |
| [`go-rouge`](https://github.com/go-rouge) | 1 | A Rouge/Pygments-class syntax highlighter — per-language lexers, token types, named themes. |
| [`go-regexp`](https://github.com/go-regexp) | 2 | An Onigmo engine shaped like the standard library's regexp, with the lookaround and backreferences RE2 cannot do. |
| [`go-datetime`](https://github.com/go-datetime) | 1 | A lenient parser for the dates people actually write. |

## Web & transports

Rendering a page without a browser, and carrying gRPC where gRPC does not go.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-webengine`](https://github.com/go-webengine) | 5 | A headless web engine: HTML and CSS laid out and painted to an image, with no Chromium — plus a service that streams those frames to a thin client. |
| [`go-browserhttp`](https://github.com/go-browserhttp) | 3 | An http.Client that presents a Chrome TLS fingerprint. |
| [`go-lsp-bridge`](https://github.com/go-lsp-bridge) | 1 | A WebSocket-to-stdio bridge for JSON-RPC language-server traffic. |
| [`grpc-transports`](https://github.com/grpc-transports) | 6 | gRPC where it is not supposed to go: over SSH, WireGuard, vsock, WebSocket and WebRTC. |
| [`go-turn`](https://github.com/go-turn) | 1 | STUN and TURN in pure Go: a relay for WebRTC peers, ephemeral credentials behind an OpenID Connect login, and a rendezvous so two peers meet with one link. |

## Realtime collaboration

Many people, one document, no server deciding who won.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-crdt`](https://github.com/go-crdt) | 2 | A replicated text document and the service that carries it between the people editing it — the same merge logic on the server and in the browser, via js/wasm. |
| [`go-yjs-relay`](https://github.com/go-yjs-relay) | 1 | A Yjs y-websocket relay hub, transport-agnostic. |

## Languages, in Go

Other languages' runtimes, written in pure Go so they embed in a Go program and compile to WebAssembly: a Ruby virtual machine with one organisation per gem it needs, and interpreters for Julia, R and C.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-embedded-ruby`](https://github.com/go-embedded-ruby) | 1 | The Ruby virtual machine — YARV bytecode, the object model, the core library, and the rbgo interpreter. |
| [`go-embedded-julia`](https://github.com/go-embedded-julia) | 1 | A Julia interpreter in pure Go, embeddable and WebAssembly-ready. |
| [`go-embedded-r`](https://github.com/go-embedded-r) | 3 | An embeddable R interpreter in pure Go, checked against GNU R 4.6.2 by an oracle harness rather than against itself. |
| [`go-embedded-c`](https://github.com/go-embedded-c) | 1 | C in pure Go: an oracle harness and a C-to-wasm32 compiler, so a notebook cell can hold C. |
| [`go-composites`](https://github.com/go-composites) | 31 | Ruby's numeric tower, collections, time and dates as composition-oriented building blocks: Result-based, Null-Object, never nil. |
| [`go-ruby-widgets`](https://github.com/go-ruby-widgets) | 3 | MVVM, widgets and a terminal toolkit, addressable from Ruby. |
| [`go-vet-analyzers`](https://github.com/go-vet-analyzers) | 2 | go vet analyzers that make the ecosystem's invariants a compile-time matter. |
| [`go-embedded-fortran`](https://github.com/go-embedded-fortran) | 1 | Fortran in pure Go for go-notebook cells: an oracle harness, a front end, and the back end a measured gate decides. |

## CPU, SIMD & numerics

Getting the machine's width out of pure Go, on all six 64-bit targets — and the scientific stack built on top of it, measured against NumPy, SciPy and mpmath rather than against itself.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-asmgen`](https://github.com/go-asmgen) | 1 | Ergonomic generation of Go-compatible Plan 9 assembly for every 64-bit Go target. |
| [`go-simd`](https://github.com/go-simd) | 26 | SIMD kernels on all six of Go's 64-bit targets — codecs, hashes, string scans, bitsets, float and int8 dot products. |
| [`go-ndarray`](https://github.com/go-ndarray) | 1 | A numpy-shaped n-dimensional array, with GEMM at vecLib parity. |
| [`go-fft`](https://github.com/go-fft) | 1 | Fast Fourier transforms at numpy and scipy accuracy, without FFTW. |
| [`go-numerics`](https://github.com/go-numerics) | 3 | The three pieces a numerical program reaches for after the array: special functions (gamma, beta, erf, Bessel, zeta), optimisation and root finding, and quadrature with ODE solvers including the stiff ones (Radau, BDF). |
| [`go-statistics`](https://github.com/go-statistics) | 2 | Probability distributions, descriptive statistics and hypothesis tests, with accuracy measured against mpmath rather than against another Go implementation. |
| [`go-approx`](https://github.com/go-approx) | 2 | Interpolation, splines and smoothing, and polynomials in the Chebyshev, Legendre, Hermite and Laguerre bases — validated against SciPy and NumPy. |
| [`go-sparse`](https://github.com/go-sparse) | 1 | Sparse matrices, the orderings that make them tractable (RCM, AMD, COLAMD), and iterative solvers. |
| [`go-dsp`](https://github.com/go-dsp) | 1 | Signal processing: filter design and filtering, spectral estimation, resampling and peak finding, following SciPy and MATLAB. |
| [`go-bignum`](https://github.com/go-bignum) | 1 | Correctly rounded elementary functions and constants on math/big.Float, at any precision and in every rounding mode — what the accuracy of everything above is checked against. |
| [`go-dataframe`](https://github.com/go-dataframe) | 1 | Labelled columnar tables: DataFrame and Series, CSV, Parquet and Arrow, group-by, joins and time series. |
| [`go-plot`](https://github.com/go-plot) | 1 | Matplotlib-class figures for the stack above, to SVG, PNG and the screen, with real LaTeX in labels. |
| [`go-notebook`](https://github.com/go-notebook) | 2 | Notebooks over that stack: a reactive compiled kernel that keeps its values and orders cells by what they use, and a browser playground that interprets the cells in WebAssembly while the libraries they call stay compiled. |
| [`go-scikit`](https://github.com/go-scikit) | 3 | The parity programme for the stack as a whole — an inventory, a bibliography and a measured status against MATLAB and Mathematica — plus its Ruby bindings. |
| [`go-geometry`](https://github.com/go-geometry) | 7 | Computational geometry ported from SciPy and Qhull: robust predicates after Shewchuk, Delaunay and Voronoi, convex hulls, k-d trees, every scipy.spatial.distance metric, and rotations with Slerp. |
| [`go-blas`](https://github.com/go-blas) | 2 | BLAS and LAPACK in pure Go, with the Fortran reference signatures and column-major storage across all four precisions: SIMD GEMM on six architectures, a stated error bound, and a netlib-exact option when bit parity is what is wanted. |

## Compression, delta & erasure

Making bytes smaller, sending only what changed, and surviving what is lost.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-compressions`](https://github.com/go-compressions) | 18 | The codecs and the halves of them that are missing elsewhere: LZFSE, LZ4 and DEFLATE wire-compatible with compress/flate both ways, a bzip2 encoder the standard library does not have, and readers for the formats it never grew — .Z, lzip, LZO1X — plus BLAKE3 and b3sum, and the CLIs that go with them. Correctness is judged against the thing itself: the official BLAKE3 vectors, compress/bzip2, and macOS's own libcompression asked what the bytes should be. |
| [`go-deltasync`](https://github.com/go-deltasync) | 7 | Delta transfer: zsync2, rdiff, zchunk, vcdiff, bita — and the one content-defined chunker they all import. Beside it, edit scripts for any sequence: Myers, patience and weighted alignment. |
| [`go-erasure`](https://github.com/go-erasure) | 2 | Erasure coding: Reed-Solomon over GF(2^16), and the Mojette transform. |

## Storage, volumes & filesystems

From a block device to a mounted filesystem, without a C library anywhere.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-volumes`](https://github.com/go-volumes) | 10 | The block layer — a device contract, NBD, pools, replicas, S3, an OCI image as a block device, GPT and MBR, the OpenBSD disklabel, and parse-hardening guards. |
| [`go-filesystems`](https://github.com/go-filesystems) | 41 | One Filesystem interface, and everything that can sit on either side of it. Underneath, the formats: ext4, xfs, btrfs, zfs, apfs, ntfs, exfat, fat32, ffs, ufs, hfsplus, iso9660, squashfs, UEFI variables, a blkid-style prober — and archives read as filesystems rather than unpacked, cab, cpio, rar, rpm, 7z (which also writes), xar and WARC, with one extractor that sniffs the format from the bytes and follows multi-volume sets. Above it, the servers that export any of them — NFSv3, SMB2, SFTP, WebDAV and an S3 object API — so an image is mounted by the host instead of only read by a program. And between the two: a host directory confined with os.Root, a read-only filesystem made writable through a spool, and the same filesystem served across a connection. |
| [`go-diskimages`](https://github.com/go-diskimages) | 6 | Disk-image formats: qcow2, raw, dmg, tart-oci, in either direction. |
| [`go-fileshare`](https://github.com/go-fileshare) | 6 | The product go-filesystems' servers make possible: one configuration and one binary sharing a disk image over SMB, NFS, WebDAV and SFTP, with an OIDC portal, per-server tokens, a file explorer and an admin console across many servers. |
| [`go-fsctl`](https://github.com/go-fsctl) | 7 | Linux kernel ioctl wrappers — zfs, btrfs, loop, device-mapper, block, copy-on-write clones. |
| [`go-fde`](https://github.com/go-fde) | 7 | Full-disk encryption: LUKS, APFS, and the plumbing that opens them. |
| [`go-encryptions`](https://github.com/go-encryptions) | 20 | The cryptography underneath: the CBC, CTR, CCM and XTS modes and ZFS's own encryption; the block ciphers the standard library does not have — Serpent, Twofish, Camellia, Kuznyechik; the Whirlpool and Streebog hashes; Argon2, a wipeable HMAC with PBKDF2, and crypt(3) password hashes; and CMS EnvelopedData. |
| [`go-theca`](https://github.com/go-theca) | 2 | Key management for an encrypted volume, aware of the hardware key that unlocks it, with a portable desktop GUI for its containers built on the toolkit. |

## Firmware, boot & trust

What runs before the kernel, and how you prove what ran.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-tpm2`](https://github.com/go-tpm2) | 9 | TPM 2.0 end to end: transports, the command layer, EFI_TCG2, measured boot, event-log replay and remote attestation. |
| [`go-coff`](https://github.com/go-coff) | 4 | PE/COFF for UEFI — an object-to-EFI linker, a signing and conversion CLI, and a self-extracting EFI packer. |
| [`go-bootloaders`](https://github.com/go-bootloaders) | 2 | GRUB and systemd-boot tooling, composed on the storage, UEFI and TPM stacks rather than reimplementing them. |
| [`cloud-boot`](https://github.com/cloud-boot) | 14 | Booting the machine: a TamaGo UEFI payload, a pure-UEFI loader that finds the distro kernel at runtime, a unified kernel image, an init, kernels, ISOs, a virtio-net driver, SEV-SNP attestation, and Windows boot-manager test infrastructure. Then its first boot: a pure-Go guest agent meant to replace cloud-init, which supports OpenBSD today, and a bounded HCL2 evaluator. Two of its repositories are neither bootloader nor kernel but the TinyGo runtime files without which GOARCH=riscv64 and GOARCH=loong64 cannot produce a baremetal UEFI binary at all — the prerequisite, kept where it is needed rather than waited on upstream. |
| [`nano-container-linux`](https://github.com/nano-container-linux) | 4 | A minimal container host — OCI initrd and PXE boot, an OpenPubKey agent. |
| [`go-redfish`](https://github.com/go-redfish) | 1 | A self-contained client for the DMTF Redfish API of a server's BMC, reading what a node draws out of band. |
| [`go-binfmt`](https://github.com/go-binfmt) | 3 | The executable formats around a firmware image: ELF to flat binary, Motorola SREC, Intel HEX and U-Boot uImage, and a pure-Go patchelf that reads and edits an ELF's interpreter, RPATH/RUNPATH and DT_NEEDED. |

## Packaging & supply chain

Building every dependency from source, signing it, and saying where it came from.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-zpkg`](https://github.com/go-zpkg) | 10 | A pure-Go package manager: the installer, the bottle builder, the recipe builder, the CI factory that publishes signed bottles, the signed source archives it builds from, and a reproducible trust root bootstrapped from a hex0 seed. Formerly go-pkgx; the organisation was renamed and its repositories transferred, so `pkgx` became `zpkgx` and the store moved from ~/.pkgx to ~/.zpkg. |
| [`go-attest`](https://github.com/go-attest) | 2 | SPDX and CycloneDX SBOMs, SLSA provenance, and Ed25519 signing that is minisign- and cosign-interoperable from one keypair. |
| [`go-versions`](https://github.com/go-versions) | 1 | Loose, pkgx-compatible semantic versions and ranges, CalVer included. |
| [`go-hamadryad`](https://github.com/go-hamadryad) | 1 | A drop-in, API-compatible substitute for spf13/cobra whose command tree is built at compile time. |
| [`go-gitsafe`](https://github.com/go-gitsafe) | 1 | Guards on what leaves a machine: a global git hook that refuses a credential in a remote URL and a write to the branch pull requests land on, a credential helper that never lets a token reach a command line, and a scope checker that reads a token's powers without printing it. |

## Virtualisation, cloud & network

microVMs, guest drivers, supervision, coordination and the network between them.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-raftkit`](https://github.com/go-raftkit) | 1 | Pure-Go building blocks for Raft replicated state machines, built on hashicorp/raft. |
| [`openweft`](https://github.com/openweft) | 71 | weft — a Go-native microVM cloud: drivers, network, block storage, HA services, runners, clients, native apps, and the loom editor built on it. |
| [`go-virtio`](https://github.com/go-virtio) | 14 | Guest virtio drivers: net, blk, gpu with virgl and Venus, console, rng, vsock, balloon, fs, sound, input. |
| [`go-proc`](https://github.com/go-proc) | 2 | A PID-1 subreaper and process supervisor, and the restart state machine that decides when to try again. |
| [`go-coord`](https://github.com/go-coord) | 1 | Cross-host coordination on etcd v3: host liveness, watches, leader election. |
| [`go-net-dhcp`](https://github.com/go-net-dhcp) | 1 | A dependency-free DHCPv4 server library. |
| [`go-net-dns`](https://github.com/go-net-dns) | 4 | DNS: a server configured in HCL, its command-line client and the library they share, and a library that validates and normalises host and service names per the RFCs. |
| [`go-net-health`](https://github.com/go-net-health) | 2 | Active health probes — stateless TCP and HTTP checks folded into a rolling verdict. |
| [`cloud-pool-managers`](https://github.com/cloud-pool-managers) | 4 | VM pool management; and, separately, the GARM providers that run ephemeral CI runners, on OpenStack instances or as macOS Tart VMs over SSH. |
| [`claimward`](https://github.com/claimward) | 6 | A WireGuard VPN with OIDC: the server, the client, and desktop apps for macOS, Linux and Windows. |
| [`go-wasmcontainers`](https://github.com/go-wasmcontainers) | 10 | A container engine for WASI workloads, speaking the Docker Engine API: the engine, a Containerfile builder, Compose, a terminal playground, a dashboard, a classroom relay, and GPU access through wasi-nn and wasi:webgpu. |
| [`go-supervise`](https://github.com/go-supervise) | 1 | A cross-platform service supervisor for Linux, macOS and Windows, beside go-proc's PID-1 half. At design stage: the layered configuration compiles to a resolved plan or a typed refusal, and nothing is supervised yet. |

## Version control & forges

Hosting Git itself: the wire protocol underneath, the forge around it, and the CI that runs on it.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-vcs`](https://github.com/go-vcs) | 5 | A light, secure Git forge — hosting, web UI, admin gRPC, Actions runners through GARM — standing on an owned implementation of the Git wire protocol v2 and pack files, fuzzed and measured against git itself, with a workflow engine that speaks the gitea-runner protocol and a local agent-facing daemon. |

## LLM serving

Putting a model behind an interface, measuring what the interface costs, and keeping what must not leave out of the request.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-llmflow`](https://github.com/go-llmflow) | 4 | An inference gateway, its measuring tools — an interleaved A/B overhead bench and a recording fake vLLM checked against a real one — AWS SigV4 signing and event-stream decoding, and checksum-validated PII recognisers. |

## Calendaring & workplace APIs

Clients for the services an organisation already runs, so a room or a calendar is scriptable from Go.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-zoom`](https://github.com/go-zoom) | 1 | A client and CLI for the Zoom Calendar API, booking Zoom Rooms as event resources. |

## Configuration management

The Puppet and Ansible stacks, in Go, without a Ruby or Python runtime.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-puppet`](https://github.com/go-puppet) | 1 | The Puppet language and its catalogue compiler. |
| [`go-pcore`](https://github.com/go-pcore) | 1 | Puppet's Pcore type system: type calculus, parser, value model, assignability lattice. |
| [`go-puppetdb`](https://github.com/go-puppetdb) | 1 | PuppetDB. |
| [`go-puppet-bolt`](https://github.com/go-puppet-bolt) | 1 | Bolt — task and plan orchestration over SSH and WinRM. |
| [`go-facter`](https://github.com/go-facter) | 1 | Fact collection. |
| [`go-hiera`](https://github.com/go-hiera) | 1 | Hierarchical data lookup. |
| [`go-eyaml`](https://github.com/go-eyaml) | 1 | eyaml — encrypted values inside Hiera data. |
| [`go-hocon`](https://github.com/go-hocon) | 1 | HOCON configuration. |
| [`go-augeas`](https://github.com/go-augeas) | 1 | The Augeas engine: a config tree, path expressions and lenses. |
| [`go-ansible`](https://github.com/go-ansible) | 9 | Ansible: inventory, variable precedence, Jinja2-compatible templating, connection and become plugins, the module protocol, and the playbook engine. |
| [`go-remoteexec`](https://github.com/go-remoteexec) | 1 | The layer both orchestrators run commands through: local, SSH and WinRM connections with sudo, su and doas escalation. |

## News, social & feeds

One reader, and a client per source it reads.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-news-reader`](https://github.com/go-news-reader) | 1 | A multi-source news and social aggregator with a go-widgets interface — Reddit, RSS, Hacker News, Usenet, Mastodon, Lemmy, Bluesky and more in one reader. |
| [`go-syndication`](https://github.com/go-syndication) | 1 | RSS, Atom and JSON Feed: parse and fetch. |
| [`go-newsgroups`](https://github.com/go-newsgroups) | 5 | Usenet, whole: NNTP, yEnc, Newznab, NZB, PAR2. |
| [`go-reddit`](https://github.com/go-reddit) | 2 | A Reddit read client, and a reader built on it. |
| [`go-mastodon`](https://github.com/go-mastodon) | 1 | A Mastodon read client. |
| [`go-lemmy`](https://github.com/go-lemmy) | 1 | A Lemmy read client. |
| [`go-hackernews`](https://github.com/go-hackernews) | 1 | A Hacker News read client. |
| [`go-atproto`](https://github.com/go-atproto) | 1 | A Bluesky / AT Protocol read client. |
| [`go-birdsite`](https://github.com/go-birdsite) | 1 | A best-effort read client for public Twitter/X timelines. |
| [`go-instagram`](https://github.com/go-instagram) | 1 | A best-effort read client for public Instagram profiles. |
| [`go-tiktok`](https://github.com/go-tiktok) | 1 | A best-effort read client for public TikTok profiles. |

## Games

Two engines hand-ported to pure Go, one of them onto bare metal.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-quake1`](https://github.com/go-quake1) | 2 | Quake 1, hand-ported from tyrquake, with a bare-metal target. |
| [`go-doom`](https://github.com/go-doom) | 1 | DOOM, hand-ported through the gore lineage, with a TamaGo bare-metal back-end. |

## The map itself

The one thing this organisation does hold: the tool that generates every page here.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-desktop`](https://github.com/go-desktop) | 2 | The ecosystem map, its generator, and the thin cross-OS desktop-session facades over the per-OS organisations (go-macos, go-freedesktop, go-mswin): sessionwatch gives one API for lock, unlock, sleep, resume and shutdown events on macOS, Linux and Windows. The generator reads the live GitHub organisation list and reconciles it against a curated classification, then writes the landing configuration, the family pages, the gem list and this profile. The reconciliation is the point: an organisation that holds code but is in no family fails the build, so the index cannot quietly omit something that exists. |

## The workshop

Tools that act on the ecosystem rather than inside it: they read every repository, and the thing they protect is that a claim made about all of them is measured rather than remembered.

| Organisation | Repos | What it holds |
| --- | --- | --- |
| [`go-fleettools`](https://github.com/go-fleettools) | 12 | Sweeps across the whole map, each answering one question and refusing to answer it vaguely: which default branches are red, which modules declare a toolchain floor below the one a fix needs, which installed tools were built with an older compiler, which repositories decode an image or a ZIP entry with no ceiling, which landing page is the odd one out — plus the shared landing design itself, a mutation runner that proves a test can fail, and a checks-waiter that refuses to call an empty check list a pass. |
| [`go-agentsync`](https://github.com/go-agentsync) | 2 | Coordination for sessions that share one machine: leases on repositories so two of them do not edit the same tree, a per-repository mailbox, and a memory index written back and read again, because an entry that reports success and then vanishes is indistinguishable from one never written. |

## Ruby gems — one organisation each

A Ruby virtual machine is only useful with a library around it, so each gem the
ecosystem needs is reimplemented in pure Go in its own `go-ruby-*` organisation:
the standard library, Rails and its dependencies, the testing stack, the Puppet
stack, database drivers, serialisation formats and template engines.

Every one of them is byte-compared against MRI where a byte comparison is
meaningful — a checksum, a `Marshal` payload, a formatted number. Where it is not
(a deflate stream, say, whose output is implementation-defined) the requirement is
interoperability in both directions instead.

Two things to know before reaching for one:

- **The gem organisation is the Ruby-facing wrapper, not always the engine.** Some
  are thin shells over an engine that lives in its own non-Ruby organisation — the
  regexp gem wraps [`go-regexp/engine`](https://github.com/go-regexp/engine), the
  sass gem wraps [`go-scss/scss`](https://github.com/go-scss/scss). If you are
  writing Go rather than Ruby, take the engine.
- **The repository inside is named after the gem**, not after the organisation:
  `go-ruby-activerecord/activerecord`.

<details><summary><strong>195 gem organisations</strong> — click to expand</summary>

[`aasm`](https://github.com/go-ruby-aasm) · [`abbrev`](https://github.com/go-ruby-abbrev) · [`acme`](https://github.com/go-ruby-acme) · [`actioncable`](https://github.com/go-ruby-actioncable) · [`actionmailer`](https://github.com/go-ruby-actionmailer) · [`actionpack`](https://github.com/go-ruby-actionpack) · [`actionview`](https://github.com/go-ruby-actionview) · [`activejob`](https://github.com/go-ruby-activejob) · [`activeldap`](https://github.com/go-ruby-activeldap) · [`activemodel`](https://github.com/go-ruby-activemodel) · [`activerecord`](https://github.com/go-ruby-activerecord) · [`activestorage`](https://github.com/go-ruby-activestorage) · [`activesupport`](https://github.com/go-ruby-activesupport) · [`addressable`](https://github.com/go-ruby-addressable) · [`age`](https://github.com/go-ruby-age) · [`arrow`](https://github.com/go-ruby-arrow) · [`async`](https://github.com/go-ruby-async) · [`augeas`](https://github.com/go-ruby-augeas) · [`base64`](https://github.com/go-ruby-base64) · [`bbolt`](https://github.com/go-ruby-bbolt) · [`bcrypt`](https://github.com/go-ruby-bcrypt) · [`benchmark`](https://github.com/go-ruby-benchmark) · [`bigdecimal`](https://github.com/go-ruby-bigdecimal) · [`bleve`](https://github.com/go-ruby-bleve) · [`builder`](https://github.com/go-ruby-builder) · [`bundler`](https://github.com/go-ruby-bundler) · [`cancancan`](https://github.com/go-ruby-cancancan) · [`capistrano`](https://github.com/go-ruby-capistrano) · [`capybara`](https://github.com/go-ruby-capybara) · [`cgi`](https://github.com/go-ruby-cgi) · [`chronic`](https://github.com/go-ruby-chronic) · [`cmath`](https://github.com/go-ruby-cmath) · [`commonmark`](https://github.com/go-ruby-commonmark) · [`complex`](https://github.com/go-ruby-complex) · [`concurrent-ruby`](https://github.com/go-ruby-concurrent-ruby) · [`confd`](https://github.com/go-ruby-confd) · [`connection-pool`](https://github.com/go-ruby-connection-pool) · [`csv`](https://github.com/go-ruby-csv) · [`date`](https://github.com/go-ruby-date) · [`deep-merge`](https://github.com/go-ruby-deep-merge) · [`devise`](https://github.com/go-ruby-devise) · [`did-you-mean`](https://github.com/go-ruby-did-you-mean) · [`digest`](https://github.com/go-ruby-digest) · [`dotenv`](https://github.com/go-ruby-dotenv) · [`dry-struct`](https://github.com/go-ruby-dry-struct) · [`dry-types`](https://github.com/go-ruby-dry-types) · [`dry-validation`](https://github.com/go-ruby-dry-validation) · [`erasure`](https://github.com/go-ruby-erasure) · [`erb`](https://github.com/go-ruby-erb) · [`erubi`](https://github.com/go-ruby-erubi) · [`etcd`](https://github.com/go-ruby-etcd) · [`excon`](https://github.com/go-ruby-excon) · [`facter`](https://github.com/go-ruby-facter) · [`factory-bot`](https://github.com/go-ruby-factory-bot) · [`faker`](https://github.com/go-ruby-faker) · [`faraday`](https://github.com/go-ruby-faraday) · [`fast-gettext`](https://github.com/go-ruby-fast-gettext) · [`fast-gettext-locale`](https://github.com/go-ruby-fast-gettext-locale) · [`find`](https://github.com/go-ruby-find) · [`format`](https://github.com/go-ruby-format) · [`friendly-id`](https://github.com/go-ruby-friendly-id) · [`fsctl`](https://github.com/go-ruby-fsctl) · [`getoptlong`](https://github.com/go-ruby-getoptlong) · [`grape`](https://github.com/go-ruby-grape) · [`graphql`](https://github.com/go-ruby-graphql) · [`grpc`](https://github.com/go-ruby-grpc) · [`haml`](https://github.com/go-ruby-haml) · [`hanami`](https://github.com/go-ruby-hanami) · [`hcl2`](https://github.com/go-ruby-hcl2) · [`hiera`](https://github.com/go-ruby-hiera) · [`hiera-eyaml`](https://github.com/go-ruby-hiera-eyaml) · [`hocon`](https://github.com/go-ruby-hocon) · [`http`](https://github.com/go-ruby-http) · [`httparty`](https://github.com/go-ruby-httparty) · [`i18n`](https://github.com/go-ruby-i18n) · [`images`](https://github.com/go-ruby-images) · [`ipaddr`](https://github.com/go-ruby-ipaddr) · [`irb`](https://github.com/go-ruby-irb) · [`jbuilder`](https://github.com/go-ruby-jbuilder) · [`jekyll`](https://github.com/go-ruby-jekyll) · [`json`](https://github.com/go-ruby-json) · [`jwt`](https://github.com/go-ruby-jwt) · [`kafka`](https://github.com/go-ruby-kafka) · [`kaminari`](https://github.com/go-ruby-kaminari) · [`kramdown`](https://github.com/go-ruby-kramdown) · [`ldap`](https://github.com/go-ruby-ldap) · [`liquid`](https://github.com/go-ruby-liquid) · [`logger`](https://github.com/go-ruby-logger) · [`mail`](https://github.com/go-ruby-mail) · [`marshal`](https://github.com/go-ruby-marshal) · [`matrix`](https://github.com/go-ruby-matrix) · [`mime-types`](https://github.com/go-ruby-mime-types) · [`minitest`](https://github.com/go-ruby-minitest) · [`money`](https://github.com/go-ruby-money) · [`mongodb`](https://github.com/go-ruby-mongodb) · [`msgpack`](https://github.com/go-ruby-msgpack) · [`multi-json`](https://github.com/go-ruby-multi-json) · [`mustache`](https://github.com/go-ruby-mustache) · [`mysql`](https://github.com/go-ruby-mysql) · [`nats`](https://github.com/go-ruby-nats) · [`net-ftp`](https://github.com/go-ruby-net-ftp) · [`net-http`](https://github.com/go-ruby-net-http) · [`net-imap`](https://github.com/go-ruby-net-imap) · [`net-pop`](https://github.com/go-ruby-net-pop) · [`net-s3`](https://github.com/go-ruby-net-s3) · [`net-sftp`](https://github.com/go-ruby-net-sftp) · [`net-smtp`](https://github.com/go-ruby-net-smtp) · [`nokogiri`](https://github.com/go-ruby-nokogiri) · [`oauth2`](https://github.com/go-ruby-oauth2) · [`observer`](https://github.com/go-ruby-observer) · [`oidc`](https://github.com/go-ruby-oidc) · [`omniauth`](https://github.com/go-ruby-omniauth) · [`openbao`](https://github.com/go-ruby-openbao) · [`openssl`](https://github.com/go-ruby-openssl) · [`openstack`](https://github.com/go-ruby-openstack) · [`opentelemetry`](https://github.com/go-ruby-opentelemetry) · [`opentype`](https://github.com/go-ruby-opentype) · [`optparse`](https://github.com/go-ruby-optparse) · [`ostruct`](https://github.com/go-ruby-ostruct) · [`pagy`](https://github.com/go-ruby-pagy) · [`paper-trail`](https://github.com/go-ruby-paper-trail) · [`parquet`](https://github.com/go-ruby-parquet) · [`parser`](https://github.com/go-ruby-parser) · [`pathname`](https://github.com/go-ruby-pathname) · [`pg`](https://github.com/go-ruby-pg) · [`prawn`](https://github.com/go-ruby-prawn) · [`prettyprint`](https://github.com/go-ruby-prettyprint) · [`prime`](https://github.com/go-ruby-prime) · [`protobuf`](https://github.com/go-ruby-protobuf) · [`pstore`](https://github.com/go-ruby-pstore) · [`public-suffix`](https://github.com/go-ruby-public-suffix) · [`puma`](https://github.com/go-ruby-puma) · [`pundit`](https://github.com/go-ruby-pundit) · [`puppet`](https://github.com/go-ruby-puppet) · [`puppet-resource-api`](https://github.com/go-ruby-puppet-resource-api) · [`racc`](https://github.com/go-ruby-racc) · [`rack`](https://github.com/go-ruby-rack) · [`rails`](https://github.com/go-ruby-rails) · [`railties`](https://github.com/go-ruby-railties) · [`rake`](https://github.com/go-ruby-rake) · [`ransack`](https://github.com/go-ruby-ransack) · [`rational`](https://github.com/go-ruby-rational) · [`rdoc`](https://github.com/go-ruby-rdoc) · [`reddit`](https://github.com/go-ruby-reddit) · [`redis`](https://github.com/go-ruby-redis) · [`regexp`](https://github.com/go-ruby-regexp) · [`reline`](https://github.com/go-ruby-reline) · [`resolv`](https://github.com/go-ruby-resolv) · [`resque`](https://github.com/go-ruby-resque) · [`rexml`](https://github.com/go-ruby-rexml) · [`roda`](https://github.com/go-ruby-roda) · [`rolify`](https://github.com/go-ruby-rolify) · [`rouge`](https://github.com/go-ruby-rouge) · [`rqrcode`](https://github.com/go-ruby-rqrcode) · [`rspec`](https://github.com/go-ruby-rspec) · [`rss`](https://github.com/go-ruby-rss) · [`rubocop`](https://github.com/go-ruby-rubocop) · [`rubygems`](https://github.com/go-ruby-rubygems) · [`saml`](https://github.com/go-ruby-saml) · [`sass`](https://github.com/go-ruby-sass) · [`scanf`](https://github.com/go-ruby-scanf) · [`securerandom`](https://github.com/go-ruby-securerandom) · [`semantic-puppet`](https://github.com/go-ruby-semantic-puppet) · [`sequel`](https://github.com/go-ruby-sequel) · [`set`](https://github.com/go-ruby-set) · [`shellwords`](https://github.com/go-ruby-shellwords) · [`shrine`](https://github.com/go-ruby-shrine) · [`sidekiq`](https://github.com/go-ruby-sidekiq) · [`simplecov`](https://github.com/go-ruby-simplecov) · [`sinatra`](https://github.com/go-ruby-sinatra) · [`slim`](https://github.com/go-ruby-slim) · [`sodium`](https://github.com/go-ruby-sodium) · [`sqlite3`](https://github.com/go-ruby-sqlite3) · [`stdlib`](https://github.com/go-ruby-stdlib) · [`stringio`](https://github.com/go-ruby-stringio) · [`strscan`](https://github.com/go-ruby-strscan) · [`syslog`](https://github.com/go-ruby-syslog) · [`thor`](https://github.com/go-ruby-thor) · [`time`](https://github.com/go-ruby-time) · [`timecop`](https://github.com/go-ruby-timecop) · [`toml`](https://github.com/go-ruby-toml) · [`tsort`](https://github.com/go-ruby-tsort) · [`typhoeus`](https://github.com/go-ruby-typhoeus) · [`tzinfo`](https://github.com/go-ruby-tzinfo) · [`unicode-normalize`](https://github.com/go-ruby-unicode-normalize) · [`uri`](https://github.com/go-ruby-uri) · [`vcr`](https://github.com/go-ruby-vcr) · [`warden`](https://github.com/go-ruby-warden) · [`webauthn`](https://github.com/go-ruby-webauthn) · [`webmock`](https://github.com/go-ruby-webmock) · [`webrick`](https://github.com/go-ruby-webrick) · [`xslt`](https://github.com/go-ruby-xslt) · [`yaml`](https://github.com/go-ruby-yaml) · [`zeitwerk`](https://github.com/go-ruby-zeitwerk) · [`zlib`](https://github.com/go-ruby-zlib)

</details>

## Held, not yet built

These organisation names are reserved and empty. They are listed so the map has no
silent gaps: an empty organisation is not a shipped one, and a name that looks like
a capability is the easiest way to believe a capability exists.

| Organisation | Intended for |
| --- | --- |
| [`go-pkgx`](https://github.com/go-pkgx) | Renamed to go-zpkg on 2026-11-09; all eight repositories were TRANSFERRED, not deleted (go-pkgx/packages answers as go-zpkg/packages, and pkgx itself as zpkgx). The name is held so the map shows a rename rather than a disappearance. |
| [`go-graphdrawing`](https://github.com/go-graphdrawing) | Graph-drawing algorithms — Sugiyama layering, force-directed placement, trees. Measured and deliberately deferred: pgf's graphdrawing is used by 5 documents in a 10,025-talk corpus. |
| [`go-grub`](https://github.com/go-grub) | Superseded in practice by go-bootloaders/grub. |
| [`go-quake2`](https://github.com/go-quake2) | A Quake II engine, after go-quake1. |
| [`go-quake3`](https://github.com/go-quake3) | A Quake III engine. |
| [`go-sicp`](https://github.com/go-sicp) | Reserved. |
| [`go-ruby-atproto`](https://github.com/go-ruby-atproto) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-birdsite`](https://github.com/go-ruby-birdsite) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-hackernews`](https://github.com/go-ruby-hackernews) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-instagram`](https://github.com/go-ruby-instagram) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-mastodon`](https://github.com/go-ruby-mastodon) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-newsgroups`](https://github.com/go-ruby-newsgroups) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-syndication`](https://github.com/go-ruby-syndication) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |
| [`go-ruby-tiktok`](https://github.com/go-ruby-tiktok) | A Ruby-facing wrapper for a social or feed client that already exists in Go. |

---

Counts are the public repositories that hold code; `.github`, `brand`, `docs` and
`<org>.github.io` are excluded. This file is generated by
[`go-desktop/catalog`](https://github.com/go-desktop/catalog) from the live GitHub
organisation list — edit `families.json` there, not this page. BSD-3-Clause · brand
assets in [go-desktop/brand](https://github.com/go-desktop/brand).
