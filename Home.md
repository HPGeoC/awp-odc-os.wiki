# Disclaimer
This is awp-odc-os's development wiki.

**Remark**: If you are looking for documentation on how to build and run awp-odc-os this is probably the wrong place. Please find the user documentation at http://hpgeoc.github.io/awp-odc-os/doc/.

# Repository Structure
## Branches
awp-odc-os repository structure is build around the two keywords **release** and **development**. **release**-versions are tested and stable. **development**-versions are branches of previous release-versions and include features planned to be included in future releases. **development**-versions are experimental, use in production is discouraged.
This structure results in a total of four default branches for awp-odc-os:
 * [master](../../tree/master) contains the latest stable version of awp-odc-os.
 * [gh-pages](../../tree/gh-pages) contains the version of the jekyll-homepage (including user guide) w.r.t. the latest stable version of awp-odc-os. This version is live: http://hpgeoc.github.io/awp-odc-os/
 * [develop](../../tree/develop) contains development version of awp-odc-os. In general this is not tested, stable, bug-free, etc.
 * [gh-pages-develop](../../tree/gh-pages-develop) contains the jekyll-homepage referring to the current development version of awp-odc-os. You can show the result locally via https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/

## Tags
Tags are snapshots (git annotated tags) of the **release** branches [master](../../tree/master) and [gh-pages](../../tree/gh-pages). They follow the nomenclature ```YYMM.V``` for [master](../../tree/master) and ```YYMM.V-jekyll``` for [gh-pages](../../tree/gh-pages). ``YY`` is the year, e.g. ``16``, at which the tag was created and ``MM`` the month respective month, e.g. ``05``. ``V`` is an increasing version number for bug fixes (no features). The version tags always match: ```1605.2-jekyll``` contains the pages for ```1605.2```. Examples are the two initial tags [1605.0](../../tree/1605.0) and [1605.0-jekyll](../../tree/1605.0-jekyll).

## This Wiki
This wiki is the developer wiki of awp-odc-os and therefore in sync with the [develop](../../tree/develop)-branch. Side effects:
 * User documentation of [develop](../../tree/develop) goes to [doc.md](../../tree/gh-pages-develop/doc.md) and not in here.
 * Before merging [develop](../../tree/develop) back to [master](../../tree/master) update the [develop](../../tree/develop/submodules/wiki) of this wiki with the latest version.