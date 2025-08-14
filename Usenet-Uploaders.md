I haven't been able to find a list or comparison of the various Usenet binary uploaders/posters out there, so I've decided to make one. Please feel free to edit this page to improve it, amend mistakes, update information, etc.

Explanation of columns:

* **Development Status**: whether the application is still actively maintained or not, based on my guess of activity
* **License Type**: whether the application is commercial (pay to use), freely available, or freely available with source code (FOSS)
* **UI Type**: the interface of the application, which is either a command line interface (CLI), graphical user interface (GUI) or background service (Daemon)
* **Multi Connections**: whether the application supports uploading via multiple connections to speed up transfers
* **SSL**: whether the application has built-in SSL support. Note that SSL support can be added to any application if a tunnel, such as stunnel, is used
* **Checking**: whether the application supports checking for the existence of posts after they have been submitted to the server, as an additional measure to ensure completion
* **Archiving**: whether the application supports automatically wrapping input files into an archive, such as RAR. Usually this is done by calling an external application. For applications that don't support this integration, archives can be prepared before uploading
* **PAR Support**: whether the application integrates PAR file creation. For applications that don't bundle integration, PAR files can be prepared manually before upload
* **Platform/Runtime**: what platform/OS the application can run under, and somewhat includes the language that the application was primarily written in. For applications which run on an interpreter, the OS will usually depend on what the interpreter can run on

Note that "Fork" indicates a feature which doesn't exist in the official version of the application, but has been added in a fork/mod of it.

| Name  | Version | Development Status | License Type | UI Type | Multi Connections | SSL | NZB | Checking | Archiving | PAR Support | Platform / Runtime
| ------------- |:-------------:| ----- | ---- |:---:|:---:|:---:|:---:|:---:|:---:|:---:| --- |
| EasyUSENET Uploader ([archive mirror](https://web.archive.org/web/*/http://abook.ws/files/EasyUsenetUploader_1.0.73.zip)) | 1.0.73 | Unmaintained | Free | GUI | Yes (max 25) | Yes | No | No | No | No | Windows |
| [GoPostStuff](https://github.com/madcowfred/GoPostStuff/) | 0.2.0 | Unmaintained; [forks updated](https://github.com/madcowfred/GoPostStuff/network) | FOSS (MIT) | CLI | Yes | Yes | [Fork](https://www.reddit.com/r/usenet/comments/42ast3/release_gopoststuff_windows_now_with_nzb_creation/) | No | No | No | Go |
| [JBinUp](https://web.archive.org/web/20190720154952/http://www.jbinup.com/en/) | 0.90 | Unmaintained | Free | GUI | Yes | Yes | No | Yes | Custom Command | Custom Command | Java |
| [NewsBin](http://newsbin.com/) | 6.90 | Active | Commercial | GUI | Yes? | Yes | No | No | No | No | Windows |
| [Newsmangler](https://github.com/madcowfred/newsmangler) | 2012-12-03 | Unmaintained; updated forks exists | FOSS | CLI | Yes | [Fork](https://github.com/nicors57/newsmangler) | Yes | No | No | No | Python |
| Newspost ([mirror](https://github.com/PietjeBell88/newspost)) | 2.1.1 | Unmaintained | FOSS (GPL2) | CLI | [Fork](https://github.com/PietjeBell88/newspost) | No | No | No | No | PAR1 | C / Any |
| [NewsUP](https://github.com/demanuel/NewsUP/) | 2020-08-20 | Stalled | FOSS (GPL3) | CLI | Yes | Yes | Yes | Yes | Custom Command| Custom Command | Perl |
| [ngPost](https://github.com/mbruel/ngPost) | 4.16 | Active | LGPL v3 | GUI + CLI (+folder monitoring) | Yes (multi servers) | Yes | Yes | No | Custom Command | Custom Command | C++11/Qt5 |
| [NxG Upper](https://github.com/Tensai75/nxg-upper) | beta7 | Active | MIT | CLI | Yes | Yes | Yes | Yes | rar | par2cmdline/ParPar | Go |
| [nntpPoster](https://github.com/boranblok/nntpPoster) | 0.12.4 | Stalled | FOSS | Daemon | Yes | Yes | Yes | No | rar | par2cmdline | .NET/Mono |
| [Nyuu](https://github.com/animetosho/Nyuu) | 0.4.2 | Active | FOSS (PD) | CLI | Yes | Yes | Yes | Yes | No | No | Node.js |
| [Postie](https://github.com/javi11/postie) | 0.0.25 | Active | MIT | Daemon/WebUI | Yes | Yes | Yes | Yes | No | par2cmdline/ParPar | Go |
| [Sanguinews](https://github.com/tdobrovolskij/sanguinews) | 0.8.0 | Last commit on 2015-10-19 | FOSS (GPL2) | CLI | Yes | Yes | Yes | Yes | No | No | Ruby |
| [yEncBin Poster](http://members.home.nl/yencbin_poster/) [site dead]; [download](https://mega.co.nz/#!uFtHmRzZ!MmgH-n-TRzTraubpnTvsWTEseX03OpPeuQXLDYp9k3M) | 1.0.457 | Unmaintained | Free | GUI | Yes (max 25) | Yes | Yes | No | rar | par2cmdline | Windows |
| [Yencee](https://sourceforge.net/projects/yencee/) | 0.17 | Unmaintained | FOSS (GPL2) | CLI | No | No | No | No | No | No | Perl |
| [Ypost](https://sourceforge.net/projects/ypost/) | 0.20 | Unmaintained | FOSS (GPL2) | CLI | No | No | No | No | No | No | C / Any |

## PowerPost Based

| Name  | Version | Development Status | License Type | UI Type | Multi Connections | SSL | NZB | Checking | Archiving | PAR Support | Platform / Runtime
| ------------- |:-------------:| ----- | ---- |:---:|:---:|:---:|:---:|:---:|:---:|:---:| --- |
| CamelSystem PowerPost ([download](https://www.binaries4all.com/powerpost/pp24_en.zip), [source](http://androidhost.org/tnc2D6v)) | 2.4 | Unmaintained | FOSS (GPL) | GUI | Yes (max 12) | No | Yes | No | No? | PAR2 | Windows |
| PowerPost 2000 | 1.3 | Unmaintained | Free? | GUI | No | No | No | No | No | No | Windows |
| [YEnc-Power-Post-A&A](http://powerpost.free.fr/) | 11b | Unmaintained | FOSS (GPL) | GUI | Yes (max 4; max 52 in "Threaded" fork) | No | In "Threaded" fork | No | No | PAR1/PAR2 | Windows |
| Yenc PowerPost-GB12 | 12.2.7.0 | Unmaintained | Free? | GUI | Yes (max 12) | No | Yes | Yes? | No | PAR1/PAR2 | Windows |

[Here's a list](http://yenc-post.org/posting.htm) of some of the PowerPost variants.