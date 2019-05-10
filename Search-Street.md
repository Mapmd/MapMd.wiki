More information about request,response and other [search street](https://map.md/api/documentation/#search-street-search-get)

````
   QuerySearch search = new QuerySearch(new QuerySearch.OnCallbackResult() {
            @Override
            public void onSuccess(JsonObject result) {
             // processing data
            }

            @Override
            public void onFailure(Throwable throwable) {

            }
        });
````
or register listener
````
search.registerOnSearchListener(new QuerySearch.OnCallbackResult() {
            @Override
            public void onSuccess(JsonObject result) {
             // processing data
            }

            @Override
            public void onFailure(Throwable throwable) {

            }
        });
````
Call function 

````
search.sendRequest("calea orheiului");
````