To start using the lib, you have to initiate it in the code. All your code then will go there.

KnackInitAsync = function ($, callback) {

    KnackInitAsync = function ($, callback) {window.$ = $;
    window.LazyLoad = LazyLoad;

    LazyLoad.js(['https://s3.amazonaws.com/soluntech-www/KnackJS/soluntech-knack-lib-min.js'], function () {

        var lib = new Soluntech({
            applicationID: 'ID IN KNACK',
            restAPIkey: 'API KEY IN KNACK',
            environment: 'development',
        });

        lib.set('OBJECTS_IDS', {
            BuyerInvoice: 'object_XX',
            ContractInvoice: 'object_XX',
            SupplierInvoice: 'object_XX',
            TimeExpense: 'object_XX'
        });

		callback();
    });
};

1. You have to find and set your appID and restAPIkey in Knack
2. You have a function called lib set which will allows you to set the object of knack and then later update, create, delete the records there.