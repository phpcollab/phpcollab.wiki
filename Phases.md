While phpCollab has always supported "phases" in projects, it has been a little cumbersome, and unclear, as to how to maintain/expand them.

Phases are located in the "languages/custom_xx.php" (where xx is language abbreviation i.e. "en") as an array item.

Example entry:
```php
$phaseArraySets = array(
    #Define the names of your phase sets
    "sets" => array(1 => "Website", 2 => "CD"),
    #List the indervitual items within each phase set.
    #Website Set
    "1" => array(0 => "Planning", 1 => "Design", 2 => "Testing", 3 => "Sign-off", 4 => "Production"),
    #CD Set
    "2" => array(0 => "Planning", 1 => "Design", 2 => "Testing", 3 => "Production")
);
``` 

To change phase names, just edit the appropriate string, for example to change "Sign-off" to "Acceptance Testing" just simply change the wording.

