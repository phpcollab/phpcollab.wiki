##Why phpCollab should be rewritten
* not modular: new features imply code hacks, patches etc. which can break things and is not a clean way to extend it
* not "modern": lack of DB abstraction layer, debugging etc.
* ...

##Ideas for v3.0
* PHP5
* Framework ([[http://www.symfony-project.com/|Symfony Framework]] is too heavy for phpC)
* Clean code / unit tests
* Web 2.0 features: tags, RSS, collaboration ...
* Improve accessibility: javascript should work everywhere, not only on Firefox and Explorer. We want to avoid problems with people using Safari, Opera, Konqueror and other minor browsers...
* Improve speed: use some AJAX capabilities. Be careful with accessibility. Should work everywhere. Also on a mobile phone.
* Import/Export capabilities and Synchronization e.g. with Google Calendar, MS Outlook, Kontact, Palm ...
* DB abstraction layer (e.g. check [[http://phplens.com/adodb/|ADOdb]] or [[http://www.woyano.com/jv/ezsql|ezSQL]]): so that different DBMS (MySQL, Postgre SQL, MS SQL Server etc.) can be used without problems
* Modular Framework. Take a look at some projects like [[http://www.oomla.org|Joomla]] and [[http://gallery.menalto.com|Gallery2]]
* phpCollab Joomla component, check the actual [[http://extensions.joomla.org/index.php?option=com_mtree&task=listcats&cat_id=1863&Itemid=35|project management components for Joomla]]