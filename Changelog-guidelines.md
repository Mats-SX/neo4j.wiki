The changelog statements are written in Markdown code, please see the [[GitHub Markdown help page|https://help.github.com/articles/markdown-basics/]] for a syntax overview.

* The changelogs are divided between minor releases, and patch releases are separated by a headline each.
  * Use five dashes for a headline.
* Each changelog statement should be one bullet point, and if applicable contain a link to a pull request in a sub-bullet point.
* Changelog statements are divided between different modules, and each module with changes in the relevant version should be headlined with a simple colon.
* If a change is made to fix a reported GitHub issue, this should be indicated by linking the relevant issue in the changelog statement. 

For 3.0 and later versions, the changelog is not divided between Community, Advanced and Enterprise editions, but instead a sub-bullet point will mark a change as enterprise-only or advanced-only.
All other changelog statements are assumed to exist in all three editions.

See the example below for reference:

###2.3.4
######Includes 2.2.6
Cypher:
* A standard bugfix changelog statement
* Fixes [#1234](broken-link) -- Summary of reported issue
* An enterprise-only feature is now finished
  * Enterprise edition specific

Kernel:
* Another standard bugfix changelog statement

###2.3.3
#####Includes 2.2.4
Server:
* Older changes, always included into the above