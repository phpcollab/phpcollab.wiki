While phpCollab has always supported "phases" in projects, it has been a little cumbersome, and unclear, as to how to maintain/expand them.

Phases are a "set" of "phases" that can be used to group various items together in a project.

Phases are located in the "languages/custom_xx.php" (where xx is language abbreviation i.e. "en") as an array item.

Example entry:
```php
$phaseArraySets = array(
    #Define the names of your phase sets
    "sets" => array(1 => "Website", 2 => "CD"),

    #List the individual items within each phase set.
    #Website Set
    "1" => array(0 => "Planning", 1 => "Design", 2 => "Testing", 3 => "Sign-off", 4 => "Production"),
    #CD Set
    "2" => array(0 => "Planning", 1 => "Design", 2 => "Testing", 3 => "Production")
);
``` 

## Edit Phase
To change phase names, edit the appropriate string, for example to change "Sign-off" to "Acceptance Testing" just simply change the wording.

## Adding Phases
There are two pieces to creating new phases.  The phase name and the "steps" of the phase.

First we need to add the new phase name to the "sets" array by adding/replacing it in the "sets" array:
```php
"sets" => array(1 => "Website", 2 => "CD", 3 => "My Awesome Name")
```

Next, we need to create the various phase names for the new set:
```php
#My Awesome Name
"3" => array(0 => "Meh", 1 => "Better", 2 => "Awesome", 3 => "Awesomest!")
```