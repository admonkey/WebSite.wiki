## fix
* Server alias path can't have a folder with the same name as one in server root path to files. [details](https://github.com/jeff-puckett/WebSite#bug_alias)
* remove deprecated mysql functions (Forum & Tables sections)
* clunky side-nav on some device widths. probably need better bootstrap template
* check login brute-force
* check user_id or admin on ajax message update
* no indexes in virtual host

## feature requests
* enable CDNs
* support for microsoft sql server, postgres, & DB2
  * custom db functions wrapping dbms functions
* remove max-height on mobile top-nav, but still allow scrolling
* sitemap/robots generator
  * full-site/multi-section navigable menus
* users
  * registration
    * ajax username/email already taken
    * email confirmation
    * mark private profile on signup
    * optional username. default email as username
    * merge LDAP users into Users table sans conflict
  * edit profile
  * profile pictures
  * create/manage user groups with privacy settings
  * wall posts
  * private messaging system
* forum 
  * reply-to-message hierarchy
  * pagination
  * up/down vote
  * audit edit history
  * remove message pages from ajax for bookmark-able URLs with anchors to individual messages
* chartist implementation
* object scaffolding
* skinnable css/themes