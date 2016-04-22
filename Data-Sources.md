# LocusZoom Data Source Overview

LocusZoom is designed to pull together data from different data sources and merge it together before plotting. LocusZoom is initialized with a `DataSources` object which contains a collection of `DataSource` objects with a unique namespace string. Data retrieval is managed by the `DataRequestor` object internally within the LocusZoom object.

## Specifying Data Sources

For API endpoints that conform to the expected LocusZoom API, we have a set of existing data source objects that can be used to retrieve data.  These can be added to a DataSources object as either objects or as a character representation. For example, first create a DataSources collection

    var data_sources = new LocusZoom.DataSources();

We've defined an "AssociationLZ" data source that can be used to retrieve p-values for single marker association studies. That can be added with

    data_sources.addSource("assoc", ["AssociationLZ", {url: "http://server.com/api/single/", params: {analysis: 3}}]);

Here we've supplied a "namespace" for this data source. When you specify a field from this data source when building a plot, you will use "namespace:field". For example, if this data source provides a "pvalue" field, you would specify "assoc:pvalue" to access that field from this data source. The second parameter can either be a custom `DataSource` object or an array where the first value is the reserved name of the data source. If that data source has properties or parameters that can be customized, those values can be passed as an object in the second position in the array. Here we've defined the URL property and set up an analysis ID parameter. If you just want to set a URL but no parameters, you can specify the URL as a simple string rather than an object. For example. 

    data_sources.addSource("ld", ["LDLZ" ,"http://server.com/api/pair/LD/"]);

See the documentation for the existing data source objects to see what parameters and properties they have.

## The Internal Workings of the DataSource Class

It is relatively straight forward to create your own `DataSource` object or to customize the behavior of an existing `DataSource` object. A `DataSource` is really just an object that can respond to a `getData()` function call. The default data sources have a `getData` method that looks roughly like this

    getData = function(state, fields, outnames, transformations) {
        return function (chain) {
            return getRequest(state, chain, fields).then(function(resp) {
                return parseResponse(resp, chain, fields, outnames, trans);
            });
        };
    };

The `getData` function should return a function that will accept data retrieved from other data sources and return data appended to that object. The idea is that data is chained through each of the data sources involved in a particular request for a panel. Each data source it responsible for taking what can before it (if anything) and merging it's own data in. 

The parameters passed to `getData` are
* `state` - this is the current "state" of the plot. This is where values like the chromosome and start/end positions are chared
* `fields` - this is an array of field names that have been requested from this data source. Note that the "namespace:" part of the name has been removed in this array
* `outnames` - this is an array with length equal to `fields` with the original requested field name. This value contains the data source namespace. The data output for each field should be given the name in this array.
* `transformations` - this is an array with length equal to `fields` with the collection of transformations functions specified by the user to be run on the returned field.

The basic format of merging new values will look something like this for record `i` and field `j`

    chain.body[i][outnames[j]] = transformations[j]( data[i][fields[j]] )

As mentioned before, instead of just returning data, we are adding it to the "data chain." The `chain` is an object with a `header` and `body`. Metadata or important parameters about the request go in the header and the data used for plotting should go in the body.

The requesting and parsing of responses should always return `Promise` objects in order to coordinate interactions between sources. 

The basic `getRequest` method looks like this

    getRequest = function(state, chain, fields) {
        return LocusZoom.createCORSPromise("GET", getURL(state, chain, fields));
    };

So if you just wanted to change the URL where data is coming from, you can override the `getURL` method of your data source object. If you needed to post data our send other information you would need to write your own `getRequest` method. This method just needs to return a Promise with the data retrieved from the API or calculated within the object.

## Creating a Data Source by extending `DataSouce`

The easiest way to create a DataSource would be to extend the base `DataSource` class and then write custom implementations of the `getURL` and `parseResuest` methods. For example

    var MySource = function(init) {
        this.parseInit(init);
    }
    MySource.prototype = Object.create(LocusZoom.Data.Source.prototype);
    MySource.prototype.constructor = MySource;
    MySource.prototype.getURL = function(state, chain, fields) {
        var analysis = state.analysis || chain.header.analysis || this.params.analysis || 3;
        return this.url + "results/?filter=analysis in " + analysis  +
            " and chromosome in  '" + state.chr + "'" +
            " and position ge " + state.start +
            " and position le " + state.end;
    };
    MySource.prototype.parseResponse = function(resp, chain, fields, outnames, trans) {
        var x = resp.data;
        var records = [];
        fields.forEach(function(f) {
            if (!(f in x)) {throw "field " + f + " not found in response";}
        });
        for(var i = 0; i < x.position.length; i++) {
            var record = {};
            for(var j=0; j<fields.length; j++) {
                var val = x[fields[j]][i];
                if (trans && trans[j]) {
                    val = trans[j](val);
                }
                record[outnames[j]] = val;
            }
            records.push(record);
        }
        var res = {header: chain.header || {}, body: records};
        return res;
    };
    MySource.SOURCE_NAME = "MyAssociationSource";

## Creating a Data Source from Scratch

Here's an example of a pair of data sources created from scratch (no assumptions about where the data is coming from).

    var MyDataSourceA = function() {
        this.baseNumber = {apple: 10, orange:100}
    };
    MyDataSourceA.prototype.getData = function(state, fields, outnames, transformations) {
       return function(chain) {
           var promise = new Promise(function(resolve, reject) {
               //overwrite any existing body
               chain.body = [];
               for(var i=0; i<state.end-state.start; i++) {
                   chain.body[i] = {};
                   chain.body[i][outnames[j]] = this.baseNumber[fields[j]] + i
                   for(var j=0; j<fields.length; j++) {
                       if (transformations[j]) {
                          chain.body[i][outnames[j]] = transformations[j]( chain.body[i][outnames[j]]  );
                       }
                    }
                }
               resolve(chain);
           }.bind(this));
           return promise;
       }.bind(this);
    };

    var MyDataSourceB = function() {
        this.addTo = "a";
    };
    MyDataSourceB.prototype.getData = function(state, fields, outnames, transformations) {
        return function(chain) {
            var promise = new Promise(function(resolve, reject) {
                //assume chain body exists
                for(var i=0; i<chain.body.length; i++) {
                    for(var j=0; j<fields.length; j++) {
                        chain.body[i][outnames[j]] = chain.body[i][this.addTo + ":" + fields[j]] + 5
                        if (transformations[j]) {
                            chain.body[i][outnames[j]] = transformations[j]( chain.body[i][outnames[j]] );
                        }
                    }
                }
                resolve(chain);
            }.bind(this));
            return promise;
        }.bind(this);
    };

If you want to test data retrieve from your data source, it's usually best to create a `Data.Requester` object yourself (which normally is done for you by the LocusZoom object). Here we create a minimal example using the above data sources.

    var ds = new LocusZoom.DataSources();
    ds.addSource("a", new MyDataSourceA());
    ds.addSource("b", new MyDataSourceB());
    var req = new LocusZoom.Data.Requester(ds);
    req.getData({start:10, end:20}, ["a:apple", "a:orange", "b:apple"]).then(function(x) {
        console.log("data retrieved:", x);
    });
 