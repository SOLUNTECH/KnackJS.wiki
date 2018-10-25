The Soluntech KnackJS lib have methods that allows you in a more simplify way to create, update and delete your records. Thoses methods are listed below and explained.

Lib create will allows you to create a record in the object you set above in the method (lib.set). Following an example:

`lib.create(lib.OBJECTS_ID.QuestionnaireAnswers, JSON.stringify({
                                            field_36: question.id,
                                            field_37: store.id,
                                            field_56: questionnaire.id,
                                            field_155: storeTemplateControl[0].id,
                                            field_38: lib.getFieldValue(question, 'field_1'),
                                            field_39: lib.getFieldValue(question, 'field_8'),
                                            field_159: countryId,
                                            field_178: geoId
                                        }))` 