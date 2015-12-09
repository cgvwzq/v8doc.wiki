# V8 Internals

I will try to organize a bunch of information and resources that helps to ~~understand~~ start with V8. This is a **WIP**, so you are welcome to give any feedback/correct any error. Note that both Chromium and V8 are on working projects, and major changes could noccur eventually making parts of this document irrelevant, though I will try to maintain it updated.

## Chromium overview

Separate processes for browser tabs to protect from bugs and crashes.

Restrict access from each rendering engine process to others.

Browser process runs the UI and manages tab and plugin processes. Tab-specific processes are called "render processes".

![](https://www.chromium.org/_/rsrc/1220197832277/developers/design-documents/multi-process-architecture/arch.png)

Browser and renderers communicate using Chromium's IPC system.

Each render process has one or more `RenderView` objects, managed by the `RenderProcess`, which correspond to tabs of content.

In general, each new window or tab opens in a new process. Thre browser will spawn a new process and instruct it to create a single `RenderView`. Sometimes it is necessary to share the render process between tabs or windows (eg: `window.open()` in Javascript, if the total number of processes is too large, or if the user has already a process open in that domain).

![](https://1-ps.googleusercontent.com/sk/bYSmB63yuhjL_l7bPRuu4R3ENi/www.igvita.com/posts/13/posa/xkernel-renderer.png.pagespeed.ic.-HcShFJuecJ18LCJhpk4.png)

Every renderer process has its own V8 instance.

### Supported models

* __Process-per-site-instance (default):__ Chromium creates a renderer process for each instance of a site the user visits. Pages from different sites are renderer independently, and separate (not connected) visits to the same site are also isolated from each other. "Site" is defined as groups of subdomains and ports (less strict than SOP). This allow pages on different subdomains to access each other via Javascript (by setting their `document.domain`). A "site instance" is a collection of connected pages from the same site, two pages are connected if they can obtain references to each other in script code.

* __Process-per-site:__ This creates fewer renderer process (use `--process-per-site` command line argument) for lower memory overhead. But can result in large renderer processes. Like process-per-site-instance model, it requires logic for swapping processes during navigation.

* __Process-per-tab:__ A set of tabs with script connection per process, that means a tab and any other tabs that it opens using Javascript code.

* __Single-process:__ In this model, both the browser and the rendering engine are run within a single OS process.

Most rendered-inititated navigations within a tab do not yet lead to process swaps. If the user follows a link, submits a form, or is redirected by a script, Chromium will not attemp to switch renderer processes in the tab if the navigation is cross-site. It is only done when typing a URL in the location bar or following a bookmark. It is gonna change, see [https://www.chromium.org/developers/design-documents/site-isolation](Site Isolation project).

Subframes are currently rendered in the same process as their parent page.

There is a limit to the number of renderer processes that Chromium will create, and it is proportional to the amount of memory on the computer (maxium 80 processes). The reuse is currently done at random, it is planned to apply heuristics to do it more intelligently.

The two classes in Chromium that represents the abstractions for the various process models are `BrowsingInstance` and `SiteInstance`.

## References

* [https://www.chromium.org/developers/design-documents/multi-process-architecture](Multi-process architecture)
* [https://www.chromium.org/developers/design-documents/displaying-a-web-page-in-chrome](How Chromium displays web pages)
* [https://www.chromium.org/developers/design-documents/inter-process-communication](Chromium's IPC system)
* [https://www.chromium.org/developers/design-documents/process-models](Process models!!!)