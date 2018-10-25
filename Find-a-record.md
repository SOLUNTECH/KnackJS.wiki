We have two methods which permits to bring records from knack, find and findById
One of the other method of the lib is the lib.find, which allows you to bring records by a specific value from a field.


    lib.find(self.OBJECTS_IDS.objectYouSet, [{
                        field: 'field_XXX',
                        operator: 'is',
                        value: 2
                    }])
                    .then(function (response) {  ...  }); // response would be all the records with this specific value


lib.findById will allow you as the name said, to bring a record by his id.

To start using the lib, you have to initiate it in the code. All your js code will be written there.


    lib.find(self.OBJECTS_IDS.objectYouSet, idRecord).then(function (response) {  ...  }); // response would be the records with the id
                    