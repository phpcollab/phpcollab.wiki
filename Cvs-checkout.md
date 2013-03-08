**Abstract**: This guide explains how to download the last development version of phpCollab.

**Intendend audience**: everybody interested to test the last version available only via CVS.

**Requirements**: a **CVS client**.
This guide explains how to configure and use [[http://www.tortoisecvs.org|TortoiseCVS]] (free). [[http://www.tortoisecvs.org/download.shtml|Download TortoiseCVS]] (suggested: version above 1.10). Install TortoiseCVS.

==CVS Checkout==

Watch the [[http://www.pbworks.net/tutorial/tortoisecvs/|Video Tutorial - Checkout phpCollab with TortoiseCVS]] made by Paolo Brocco.

Checkout means that you will download the entire module (a project is calles like that in CVS) from scratch.

Click with the right mouse button on a folder, e.g. on C:\www, from the menu click on "CVS Checkout..." then insert these details:

**CVSROOT**:
:pserver:[[mailto:anonymous@phpcollab.cvs.sourceforge.net|anonymous@phpcollab.cvs.sourceforge.net]]:/cvsroot/phpcollab

**Protocol** (should be already be set correctly):
Password server (:pserver:)

**Server**:
phpcollab.cvs.sourceforge.net

**Repository folder**:
/cvsroot/phpcollab

**User name**:
anonymous

**Module**
phpcollab-2.5

Click on "OK": TortoiseCVS will begin to download "phpcollab-2.5" inside C:\www (or any other folder you've chosen).

==CVS Update==

As the name suggests, update will **only download the new or modified files**, synchronizing your local version with the last available version on the server. Do an update if you have already done a checkout previously (in the past hours or days). This will result in a faster download (compared to the checkout, which downloads everything from scratch).

Click with the right mouse button on the phpcollab-2.5 folder, e.g. on C:\www\phpcollab-2.5, from the menu click on "CVS Update" and wait. Click "OK" when it's done.