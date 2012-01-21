# # Formal <nowiki>LinuxCNC</nowiki> Documents in V2.5

## Contents
<toc>

## # Introduction

With the introduction of <nowiki>LinuxCNC</nowiki> V2.5 comes a new method of generating the formal <nowiki>LinuxCNC</nowiki> documentation. The <nowiki>LyX</nowiki> document processor is no longer used. It has been replaced by a collection of tools known familiarly as <nowiki>AsciiDoc</nowiki>. This collection consists of <nowiki>AsciiDoc</nowiki>, dblatex, PDFTex, the a2x toolchain manager, and assorted scripts, filters, and stylesheets. Documentation about <nowiki>AsciiDoc</nowiki> and associated tools is available on the [AsciiDoc website](http://www.methods.co.nz/asciidoc/).

The purpose of this note is to provide <nowiki>LinuxCNC</nowiki> documentation writers with an overview of the new process. All directory locations discussed below are relative to the top-level directory in a <nowiki>LinuxCNC</nowiki> distribution. These locations can be changed by modifying variables defined in the supporting <nowiki>(Sub)Makefile</nowiki>.

[the following statement is copied directly from [BeyondWiki](BeyondWiki.html) with only a change to <nowiki>LinuxCNC</nowiki>] The <nowiki>LinuxCNC</nowiki> documentation is licensed under the GFDL with no cover texts and no invariant texts, and some portions are dual licensed under the GFDL and the GPL (the dual license makes it clear that those portions of the documentation may be used freely within the source code, for instance in source code comments or in user interface text).  All new contributions should be dual licensed.


## # Source File Preparation

Unlike <nowiki>LyX</nowiki>, <nowiki>AsciiDoc</nowiki> does not have a specialized GUI-based editor available. A documentation writer uses an ordinary text editor to create a <nowiki>AsciiDoc</nowiki> source file which contain plains text with text-based <nowiki>AsciiDoc</nowiki> markup. The markup is described on the [AsciiDoc website](http://www.methods.co.nz/asciidoc/). Markup cheatsheets are available for the impatient at [http://powerman.name/doc/asciidoc-index](http://powerman.name/doc/asciidoc-index). Be sure to follow the cheatsheet for the version of <nowiki>AsciiDoc</nowiki> being used. <nowiki>AsciiDoc</nowiki> Version 8.5.2 is distributed with Ubuntu 10.04LTS. The easiest way to get familiar with the markup is to choose an interesting existing <nowiki>LinuxCNC</nowiki> document and examine its source file(s).

The V2.5 documentation effort was jump-started by mechanically translating the V2.4 <nowiki>LyX</nowiki> source files into <nowiki>AsciiDoc</nowiki> source files. In the process, "place keeper" source files for a number of languages were created by simply copying over the English-language files. There is an active effort to generate French-language versions of the files, but most other language versions need contributors.

Current practice is to name a source file written in English simply as <tt><filename>.txt</tt> and to name the similar file rewritten in another language as <tt><filename>_<language code>.txt</tt> where <tt><language code></tt> is the ISO 636-1 two-character string for the language such as <tt>de</tt>, <tt>es</tt>, <tt>fr</tt>, <tt>pl</tt>, <tt>ru</tt>, etc. <nowiki>AsciiDoc</nowiki> knows about UTF-8 character sets but the full <nowiki>LinuxCNC</nowiki> documentation toolchains may be a bit shakey on the subject, so test...test...test. 

The resulting source files are placed into appropriate directories below <tt>./docs/src</tt> in the <nowiki>LinuxCNC</nowiki> distribution.

A documentation writer uses various means such as an interactive graphic editor, programmatic output, and screen capture to create the image files referenced in the <nowiki>AsciiDoc</nowiki> source files. While the state of image processing is still somewhat in flux in the <nowiki>LinuxCNC</nowiki> documentation toolchains, current documentation includes images sourced in PNG, EPS, GIF, and JPG/JFIF formats. Some CAD-generated drawings originally sourced in DXF have been preprocessed into EPS. We are trying to tighten the requirements on formats used. Formats such as SVG capable of capturing vector graphics are preferred over bit-mapped formats for almost all purposes except screen captures and icons, and lossless formats such as PNG are preferred over lossy alternatives for bitmapped graphics.

Good file-management practice dictates placing the image files into appropriate <tt>images</tt> directories below the directories in which their referencing source files are placed, but this discipline has not been applied universally.

## # The PDF Documentation Toolchain

The <nowiki>AsciiDoc</nowiki> source files are processed into PDF via the toolchain shown below. Note that the processing of image files is not depicted, nor is the extraction, aggregation, and processing of information needed to create tables of contents, indices, and the like. 

<html><center><img src="http://wiki.linuxcnc.org/uploads/EMC2PDFDocChain-50scale-Cairo.png"></center></html>

The resulting PDF files are placed into the <tt>./docs/src</tt> directory and hard links to them are created in the <tt>./docs</tt> directory.

There is a lively, ongoing debate among the <nowiki>LinuxCNC</nowiki> developers about how to organize the PDF documentation. The existing organization into individual manuals based on themes like <b>Developer</b>, <b>Integrator</b>, and <b>User</b> is subject to change; one possibility is that the team will decide to produce a single, comprehensive PDF manual. The current organization is imposed in the <tt>make</tt> process, not in the individual source files.

## # The HTML Documentation Toolchain

The same <nowiki>AsciiDoc</nowiki> source files are processed into HTML via the toolchain shown below. Note that the processing of image files is not depicted, nor is the extraction, aggregation, and processing of information needed to create tables of contents, indices, and to resolve hyperlinks (cross references). The HTML is being generated in such a way that it can be browsed locally, without accessing the Internet, as well as accessed in the normal way via a Web server. 

<html><center><img src="http://wiki.linuxcnc.org/uploads/EMC2HTMLDocChain-Cairo.png"></center></html>

The resulting HTML files are placed into the <tt>./docs/html</tt> directory and below, as are any local image files that the HTML references.

At the moment, the <nowiki>LinuxCNC</nowiki> Development Team is experimenting with several different approaches for realizing mathematical expressions (entered into <nowiki>AsciiDoc</nowiki> source files in <tt>latexmath</tt> notation) in the HTML documentation. One approach embeds the expressions as data in the HTML file to be rendered by the browser, another renders the expressions into image files that are referenced from the HTML file and must be stored along with the HTML files.

## # The Man-Page Documentation Toolchains

The <nowiki>LinuxCNC</nowiki> distribution contains traditional <nowiki>Unix/Linux</nowiki> man-page files which can be accessed from the command line in the usual way. As a convenience to users, the <nowiki>LinuxCNC</nowiki> V2.5 documentation process gathers a list of these man-page files, orders it, and from it produces collections of pages in both PDF and HTML format. 

The HTML formatted documentation is generated directly from the man-page format using <tt>groff</tt>. The PDF formatted documentation is generated from the man-page format in a two-step process using <tt>groff</tt> to generate intermediary <nowiki>PostScript</nowiki> which is then processed using <tt>ps2pdf</tt> to generate PDF. Again, there is auxiliary processing to create tables of contents and the like.

## # The <tt>Make</tt> Recipes for Generating the Formal <nowiki>LinuxCNC</nowiki> Documentation

The file <tt><nowiki>./docs/src/Submakefile</nowiki></tt> contains a large number of rules that define the recipes for generating the <nowiki>LinuxCNC</nowiki> documentation in HTML and PDF formats from the source files discussed above.

In broad outline, these recipes tell make how to group the <nowiki>AsciiDoc</nowiki> source files according to language edition, document organization, etc., how to generate auxiliary files and intermediary files if needed, how to invoke the toolchains described above with appropriate attributes and options set to achieve the desired results, and how to place the results into the proper directories. Many of the lines in <tt><nowiki>./docs/src/Submakefile</nowiki></tt> deal with the definitions of variables needed in the rules that make up the recipes. It's a riveting read (not!).

NOTE: <tt><nowiki>./docs/src/Submakefile</nowiki></tt> must be modified when <nowiki>AsciiDoc</nowiki> source files are added so that they will be recognized, or when, for example, the organization of the PDF documents is to be changed.

## # A Peek Under the Covers of the Documentation Build Process

Invoking the <tt>./configure</tt> script while in the <tt>./src</tt> directory generates the file <tt><nowiki>./src/Makefile.inc</nowiki></tt> which defines variables needed during the <nowiki>LinuxCNC</nowiki> make process. Among them are three variables <tt>BUILD_DOCS</tt>, <tt>BUILD_DOCS_PDF</tt>, and <tt>BUILD_DOCS_HTML</tt> which are used during document processing. Depending on the presence or absence of the configure-script option <tt>--enable-build-documentation</tt> and its optional values <tt>=pdf</tt> or <tt>=html</tt>, the variable <tt>BUILD_DOCS</tt> can take the values <tt>yes</tt> or <tt>no</tt>, and the others the values <tt>yes</tt> or <tt>no</tt> or nothing.

The <tt><nowiki>./src/Makefile</nowiki></tt> file explicitly 'includes' the above mentioned file <tt><nowiki>./src/Makefile.inc</nowiki></tt> and also any files named <tt><nowiki>SubMakefile</nowiki></tt> it can find, in particular <tt><nowiki>./docs/src/SubMakefile</nowiki></tt>.

When in the <tt>./src</tt> directory, invoking <tt>make</tt> with an appropriate target such as <tt>docs</tt>, <tt>pdfdocs</tt>, <tt>htmldocs</tt> will trigger the appropriate recipes in <tt><nowiki>./docs/src/Submakefile</nowiki></tt> if and only if the <tt>BUILD_...</tt> variables have been defined in <tt><nowiki>./src/Makefile.inc</nowiki></tt> with values that allow it.

When in the <tt>./docs/src</tt> directory, invoking <tt>make</tt> with an appropriate target triggers recipes in the local <tt>Makefile</tt> which (recursively) invoke <tt>make</tt> running in the <tt>./src</tt> directory with the same target, which reduces to the previous case. The difference is visible to the user in messages emitted by <tt>make</tt>. The primary <tt>make</tt> process prefaces its messages with the string '<tt>make:</tt>'. The secondary <tt>make</tt> prefaces its messages with the string '<tt>make[1]:</tt>'. The <tt>BUILD_...</tt> variables have to have been defined properly before invoking <tt>make</tt> in the <tt>./doc/src</tt> directory.

## # Getting and Submitting Material

Parties interested in contributing to the formal <nowiki>LinuxCNC</nowiki> V2.5 documentation are urged, before anything else, to join the relevant communication channels such as the linuxcnc-developers mail list or the linuxcnc-developers IRC. See the Communications Section in the [LinuxCNCKnowledgeBase.](LinuxCNCKnowledgeBase..html)

The <nowiki>LinuxCNC</nowiki> Development Team uses a distributed revision control system named <tt>git</tt> to manage all of the <nowiki>LinuxCNC</nowiki> software including its documentation. See [Getting the source with git](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Installing_LinuxCNC#Getting_the_source_with_git) for instruction on downloading the latest V2.5 sources. The sources also can be browsed through the [linuxcnc gitweb](http://git.linuxcnc.org), although this is an inconvenient keyhole through which to look if one is just coming to grips with the distribution.  The <nowiki>LinuxCNC</nowiki> <nowiki>BuildBot</nowiki> processes relevant <tt>git</tt> branches, including the V2.5 branch, frequently and posts the resulting <nowiki>LinuxCNC</nowiki> documentation to [http://www.linuxcnc.org/docs/](http://www.linuxcnc.org/docs/) for browsing and download.

Authorization will be required before edited and new files can be submitted to the <tt>git</tt> server.

The <nowiki>LinuxCNC</nowiki> Development Team tracks bugs and feature-requests in, what else, online [bug and feature trackers](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Trackers). These are the preferred methods of submitting problem statements and suggestions for new capabilities.

## # What I Didn't Tell You

I've left out lots of details, for example, about the image file processing and about the creation of the tables of content, the indices, and the cross references, which concerns other files in the <tt>./docs/src</tt> directory and their processing. There is more esoterica concerning files in the <tt>./debian</tt> directory and their processing. There are undoubtedly things I don't know I don't know. You'll learn as you go along.


This page was created 20111129 by Kent A Reed and edited 20120120 by same to reflect <nowiki>LinuxCNC</nowiki>
