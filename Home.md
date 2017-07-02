# Welcome to the openItv wiki!

## New!

* [ITV Discovery APIs Documentation](http://io.itv.com/fnord/published/index.html)
* [ITV Hub Playlist Generation](ITV-Hub-Playlist-Generation)

## Swagger (Open API) specifications for the ITV Hub and Mercury APIs

* [Swagger UI](http://mermade.github.io/swagger/index.html?url=https://raw.githubusercontent.com/Mermade/openItv/master/mercury/swagger.json)
* [![Swagger Badge](http://dgrechka.net/swagger_validator_content_type_proxy.php? url=https%3A%2F%2Fraw.githubusercontent.com/Mermade/openItv/master/mercury/swagger.json)](https://online.swagger.io/validator?url=https%3A%2F%2Fraw.githubusercontent.com/Mermade/openItv/master/mercury/swagger.json)

#### Example of using the API with the [Open Nitro Engine](http://github.com/mermade/bbcparse) and [jgeXml Xml2Json](http://github.com/mermade/jgexml)

````javascript
var itv = require('./openItv.js');
var nitro = require('bbcparse/nitroSdk.js');
var xml2j = require('jgexml/xml2json.js');

var query = nitro.newQuery();
query.add(itv.commonBroadcasterItv)
	.add(itv.commonScreensizeBig);

var options = {};
options.Accept = 'application/xml';
nitro.make_request(itv.host,itv.getApi(itv.commonTargetXml,itv.commonPlatformMobile),'',query,options,function(obj){
	var json = xml2j.xml2json(obj);
	console.log(JSON.stringify(json,null,2));
});
````

#### Please consult the 'pages' sidebar of this Wiki for various reference data.