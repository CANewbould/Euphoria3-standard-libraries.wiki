Welcome to the Euphoria3-standard-libraries wiki!

When complete this project will offer a complete transitional pathway from RDS Euphoria, as provided "out of the box", and Open Euphoria (OE). Any user of the RDS Interpreter will be able to choose a set of extension "standard" library modules suitable for any development based on an existing OE solution and/or one which is intended for use by both Interpreters without internal code changes.

At present the project consists of a README at the root, this Wiki and the following folders:

* _euphoria311\bin_, containing core interpreter material
* _euphoria312_, partially populated
* _euphoria320_, partially populated
* _euphoria321_, partially populated

The first "version" folder holds versions of the last RDS Euphoria Interpreter issued. Higher numbered versions add library modules to this Core Interpreter; no other Interpreter is required.

For the other folders, sub-folders for example programs (_demos_), library modules (_include_), and associated documentation (_docs_) have been created. For both Versions 3.1.2 and 3.2.0 the library modules consist of the material in the original RDS modules re-cast into the same arrangement as in all Open Euphoria versions (4.0 and later) and placed in a _std_ sub-folder. Version 3.2.1 takes this further, adding extra modules and augmenting existing ones, with the material being as close as possible to that found in Open Euphoria. An obvious distinction is that RDS Euphoria has no provision for default parameters, so care must be taken when using V3.2.1 to ensure that there is a one-to-one match between parameters in a routine call and the arguments listed in a routine's signature.

There is a match between a library module and a documentary entry. For example, a file called _text.e_ in the _std_ folder of _include_ has its documentation (_text.e.html_) inside the _std_ folder of _docs_. This naming pattern applies throughout. The form of the documentation broadly follows that in the corresponding Open Euphoria documentation but uses a different approach to its creation. (For what it is worth, both use methods of embedding the documentation within the code, using comment, and both use the _creole_ markup language.)

Example files take several different forms. Some are taken from the original RDS distribution or a later Open Euphoria modification; these are placed at the "lowest" point in the hierarchy where they run as intended. Thus they will also run successfully using modules from a higher version numbered set. (Through backwards compatibility, they should also run on any version of Open Euphoria as well!) Others consist of collecting together the various "tests" cited as "examples" in the Open Euphoria documentation for any given routine. The convention adopted is that, for example, tests of routines in the module _search.e_ are to be found in _demos/std/search.ex_ within the same version's sub-folder.

As there is no equivalent of _eu.cfg_ in RDS Euphoria, to ensure smooth running of any of these extension library "systems" you will probably find it useful to create a script/batch file to specify the precise environment you want to work in. This involves calling the v3.1.1 Core Interpreter, whilst "pointing" to the desired location for the library modules of choice. You will probably need to define _EUINC_ to make this work.
 
This wiki will update periodically, to give details of changes and additions. Commit messages can be inspected if you wish to find out when a different version of a file was pushed. Note, however, that within each code module is a date-stamped record of all version changes.
