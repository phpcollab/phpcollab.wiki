## Frequently Asked Questions (FAQ)

* **Q: I forgot my administrator account password. What can I do?**
* **A:** You can manually change the password in the database to one of the following values which sets the password to abc123. Once you change the value, you may login and change the password to something different.
Use the values listed below based on what encryption method you are using:
    * Crypt: ab3z4hnHA5WdU
    * MD5: e99a18c428cb38d5f260853678922e03
    * Plain: abc123

***

* **Q: I can't upload large files**
* **A:** PHP uses several settings for restricting the size of attachments.  Check the following items:

    **settings.php**
    `$maxFileSize`

    **php.ini**
    > * session.gc_maxlifetime
    > * max_input_time
    > * max_execution_time
    > * upload_max_filesize
    > * post_max_size

    **per project setting**
    > check to see if the project has set an upload limit

***
