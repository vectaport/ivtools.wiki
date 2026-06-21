# The people of ivtools

ivtools is, as the home page says, both highly personal and highly
collaborative. The personal part runs through the other pages of this wiki. This
one is for the collaborative part -- the people whose hands are in the code, and
the people whose work ivtools was built on top of. Everything here is drawn from
the roster and acknowledgements that have lived in the README since the early
releases; this page just tells it as a story instead of a list.

## The ones who stood before

ivtools did not start from nothing. It started from idraw, and idraw came from a
remarkable group of people at Stanford in the 1980s. **Mark Linton** led the
work, and anyone who knows that he also wrote dbx will not be surprised that the
layering came out clean. With him on InterViews 3.1 were **John Vlissides**,
**Paul Calder**, **John Interrante**, **Scott Stanton**, and **Steven Tang**.

Two of those names matter especially to the shape of ivtools. **Paul Calder**
did a first draft of the drawing framework inside idraw, in the iv-2.6 era,
before the Unidraw that most people know -- and he later took the glyph idea
toward structured documents, a road ivtools did not follow. **John Vlissides**
built the Unidraw that ivtools rests on to this day, and the Design Patterns the
world later learned were in no small part the patterns he had found while
building exactly that. Working in idraw and Unidraw never felt like applying
someone else's patterns; it felt like recognizing your own work in theirs. The
ground was already prepared to receive it.

idraw itself was an open-source descendant of the original MacDraw -- the
program, with MacWrite, that taught most people what direct manipulation was. So
the lineage reaches back through Stanford to Apple, and the debt is real and
gladly owed.

## The ones who built ivtools

The README keeps a roster of ivtools programmers. Alongside Scott Johnston it
names **Jorge Gautier**, **Brian Hogencamp**, **Rick Kissh** (Richard B. Kissh),
and **Eric Kahler** (Eric F. Kahler).

Their fingerprints are specific and still in the tree. **Richard B. Kissh**,
under contract to Vectaport, originated the graylevel raster and painting
mechanisms of OverlayUnidraw, along with the shared-memory rasters and the
asynchronous incremental download of rasters -- the imaging guts. **Eric
F. Kahler** wrote the ivdl URL-downloading utility, the piece that let the
editors reach out over the network for their data. **Jorge Gautier** and **Brian
Hogencamp** are named in the roster as well; their stories belong to the era
pages where the work they touched is told.

## The deeper root: ComUtil and Triple Vision

The command-interpreter side of ivtools has a root older than ivtools itself. The
ComUtil library -- the scanner-and-parser foundation that ComTerp grew from --
was originally developed at **Triple Vision Inc.** under NSF Grant ISI-8521259.
The authors of record are **Robert C. Fitch**, **Richard A. Fundakowski**,
**Robert K. Graber**, and **Scott E. Johnston**. ComTerp, and everything built
on it -- comdraw, drawserv, the whole scriptable-editor idea -- traces back
through ComUtil to that Triple Vision work.

## Contributors and friends of the project

A drawing editor accumulates kindnesses. **David B. Hollenbeck** contributed the
StrChooser class and the glyph-based Motif-look pull-down menus of
OverlayUnidraw. **Keung Chi Ng** of IET Inc. gave years of feedback and proved
the frameworks viable by building real vertical applications on top of
OverlayUnidraw, FrameUnidraw, and GraphUnidraw. The text-editor example came from
**Jan Andersson** of Torpa Konsult AB; the scrollable example built on code from
**Chen Wang**; the Date and Time classes came from **K. E. Gorlen**'s NIHCL at
the National Institutes of Health.

Configs, ports, and patches came from many hands: **Neal Becker** (HPUX),
**Bruno Delfosse** at Thomson CSF (Alpha), **M. Rasit Eskicioglu** at Alberta
(Solaris feedback), **Todd Gruhn** (NetBSD), **Adam Zell** (the gcc-2.5 patch
that kept Unidraw building), **Guenter Geiger** (Debian packaging and the man
pages), **Doug Scott** of MiXViews (shift-key handling), and the **PDP++** group
at Carnegie Mellon's Department of Psychiatry (Randall C. O'Reilly et al.), whose
patches to iv-3.2a were folded in.

## Standing on other libraries

ivtools leans on third-party work and names it: **clippoly** from Klamer Schutte
for polygon intersection; **ACE** from Doug Schmidt for the networking
middleware; **qhull** from the University of Minnesota Geometry Center;
**pstoedit** from Wolfgang Glunz; **ghostscript** from L. Peter Deutsch and
Aladdin Systems; **djpeg** from the JPEG group; **giftopnm** from Jef
Poskanzer's pbmplus; the **TIFF** library from Sam Leffler; and the algebra3
vector/matrix routines from Jean-Francois Doue.

## Who paid for the time

The work was not free to make. Vectaport Inc. carried the balance of it, with
support from IET Inc. through ARPA subcontracts (DACA76-93-C-0025 and
DACA76-97-C-0005), from Applied Sciences Inc. of San Francisco through a Phase II
NASA Ames SBIR subcontract, and from IET directly employing Scott Johnston from
April 1999 through August 2000 with the freedom to evolve ivtools and its related
open-source frameworks as part of the job.

---

*Source: the ivtools README roster and acknowledgements. Names and roles here are
taken from that record; the longer stories of the people and the eras live on the
other pages of this wiki.*