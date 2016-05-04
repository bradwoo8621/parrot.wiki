```javascript
// create by array
var codeTableA = $pt.createCodeTable([
            {id: '1', text: 't1'},
            {id: '2', text: 't2'}
]);

// use default remote visitor
var codeTableB = $pt.createCodeTable({
            url: someUrl,
            data: {}             // optional, 
});

// use customized remote visitor, 
// here the code table index only be initialized when not found in session storage
// if want to initialize per html, simply change the initial value of codeTableIndex to null and check it in getCodeTableIndex method
var codeTableIndex = {};
// returns a promise anyway
var getCodeTableIndex = function(async) {
            var sessionStorage = $.initNamespaceStorage('code-table-index').sessionStorage; // code-table-index is unique key in session storage
            var index = sessionStorage.get('index');                                // find from session storage
            if (index) {
                        // existed, return an immediately resolved promise
                        return $.Deferred(function(deferred) {deferred.resolve()}).promise();
            } else {
                        return $.ajax({
                                    dataType: "json",
                                    url: jsonURL,                                                   // jsonURL is the server location of code table index file
                                    cache: false,
                                    async: async != null ? async : true                 // default is async 
                        }).done(function(data) {
                                    // get index json successfully
                                    codeTableIndex = data;                                  // attach to current page
                                    sessionStorage.set('index', data);                   // save to session storage
                        }).fail(function() {
                                    // do something, such as logging errors
                        });
            }
};
var getFromCodeTableIndex = function(url) {
            var key = parseUrl(url);                                                          // parse url to get code table key, implements it by yourself
            return codeTableIndex[key];
};
// options has 4 properties: url, data, quiet, async, quiet is not used in sample.
var CustomizedRemoteVisitor = function(options) {
            var url = options.url;
            var quiet = options.quiet;
            var async = options.async;
            var data = options.data;
            
            var deferred = $.Deferred();
            getCodeTableIndex(async).always(function() {
                        var codeTableUrlInIndex = getFromCodeTableIndex(url);
                        if (codeTableUrlInIndex) {
                                    // find in code table index
                                    $.ajax({
                                                type: "GET",
                                                url: codeTableUrlInIndex,                   // must be full path, needs to add url context prefix by yourself, it can be analyzed by current browser url
                                                dataType: "json",
                                                cache: true,
                                                async: async
                                    }).done(function(data, status, jqXHR) {
                                                deferred.resolve(data, status, jqXHR);
                                    }).fail(function(jqXHR, status, errorThrown) {
                                                deferred.reject(jqXHR, status, errorThrown);
                                    });
                        } else {
                                    // find via service url anyway
                                    $.ajax({
                                                type: ‘POST’,                                      // use post to avoid browser cache
                                                url: url,                                                 // use original url
                                                dataType: "json",                                 // get from service, so it is optional
                                                async: async,
                                                data: data,
                                    }).done(function(data, status, jqXHR) {
                                                deferred.resolve(data, status, jqXHR);
                                    }).fail(function(jqXHR, status, errorThrown) {
                                                deferred.reject(jqXHR, status, errorThrown);
                                    });
                        }
            });
            return deferred;
};

var codeTableC = $pt.createCodeTable({
            url: someUrl,
            data: {},                        // optional
            proxy: customizedRemoteVisitor
});

// or

$pt.ComponentConstants.CODETABLE_REMOTE_PROXY = customizedRemoteVisitor;
var codeTableD = $pt.createCodeTable({
            url: someUrl,
            data: {}                         // optional
});

// priority as below,
// specific in codetable constuctor > global constants > default implementation

// sample of code table index file as below
// file as /codetable/codeTableIndex.json
{
            "codeTableA": "/codetable/codeTableA.json",
            "codeTableB": "/codetable/codeTableB.json",
            "codeTableC": "/codetable/codeTableC.json",
}

// sample of code table file as below
// file as /codetable/codeTableA.json
[
            {"id": "1", "text": "A"},
            {"id": "2", "text": "B"}
]
```