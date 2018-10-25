This library provide you a simplify way of editing your objects with three methods, create, update and delete.


a. The method lib.create will bring you the possibility of creating a record in your object you set earlier in your code (lib.set). Example below:


    lib.create(lib.OBJECTS_ID.nameofYourObjectSet, JSON.stringify({
                                            field_36: XXX, //Choose field to enter value you wish
                                            field_37: id,
                                            field_56: date
                                        }))

b. The method lib.update will bring you the possibility of updating a record and his fields in your object you set earlier in your code (lib.set). Example below:


    lib.update(lib.OBJECTS_ID.nameOfYourObjectSet, record.id, JSON.stringify({
                    field_157: account
                }))

c. Finally the method lib.delete which will bring you the option of deleting your record selected in the object


    lib.delete(self.OBJECTS_IDS.nameOfYourObjectSet, record.id)