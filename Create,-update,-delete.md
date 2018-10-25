The Soluntech KnackJS lib have methods that allows you in a more simplify way to create, update and delete your records. Thoses methods are listed below and explained.

Lib create will allows you to create a record in the object you set above in the method (lib.set). Following an example:

`lib.create(lib.OBJECTS_ID.nameOfYourObject, JSON.stringify({
                                            field_36: XXX,
                                            field_37: id,
                                            field_56: date
                                        }))` 