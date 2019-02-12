## Why phpCollab should be rewritten
* not modular: new features imply code hacks, patches etc. which can break things and is not a clean way to extend it
* not "modern": lack of DB abstraction layer, debugging etc.
* ...

## Ideas for v3.0
* PHP5
* Framework ([Symfony Framework](http://www.symfony-project.com/) is too heavy for phpC)
* Clean code / unit tests
* Web 2.0 features: tags, RSS, collaboration ...
* Improve accessibility: javascript should work everywhere, not only on Firefox and Explorer. We want to avoid problems with people using Safari, Opera, Konqueror and other minor browsers...
* Improve speed: use some AJAX capabilities. Be careful with accessibility. Should work everywhere. Also on a mobile phone.
* Import/Export capabilities and Synchronization e.g. with Google Calendar, MS Outlook, Kontact, Palm ...
* DB abstraction layer (e.g. check [ADOdb](http://phplens.com/adodb/) or [ezSQL](http://www.woyano.com/jv/ezsql)): so that different DBMS (MySQL, Postgre SQL, MS SQL Server etc.) can be used without problems
* Modular Framework. Take a look at some projects like [Joomla](http://www.joomla.org) and [Galery2](http://gallery.menalto.com)
* phpCollab Joomla component, check the actual [project management components for Joomla](http://extensions.joomla.org/index.php?option=com_mtree&task=listcats&cat_id=1863&Itemid=35)