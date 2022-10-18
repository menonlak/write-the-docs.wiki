Welcome to the write-the-docs wiki!
# Putting it all together
Let’s pull together the various parts we’ve worked on and bring them together to showcase the full example.
## Surfreport
Contains information about surfing conditions, including the surf height, water temperature, wind, and tide. Also provides an overall recommendation about whether to go surfing.
## Endpoints
### GET
`surfreport/{beachId}`
Gets the surf conditions for a specific beach ID
## Parameters
### Path parameters
<html>
<body>
<!--StartFragment-->

Path parameter | Description
-- | --
{beachId} | The value for the beach you want to look up. Valid beachId values are available from our site at sampleurl.com.

<!--EndFragment-->
</body>
</html>
## Query string parameters
<html>
<body>
<!--StartFragment-->

Query string parameter | Required / optional | Description | Type
-- | -- | -- | --
days | Optional | The number of days to include in the response. Default is 3. | Integer
time | Optional | If you include the time, then only the current hour will be returned in the response. | Integer. Unix format (ms since 1970) in UTC.

<h2 id="sample-request" style="box-sizing: border-box; font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-weight: 500; line-height: 1.1; color: rgb(68, 68, 68); margin-top: -8px; margin-bottom: 25px; font-size: 24px; padding-top: 20px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Sample request<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://idratherbewriting.com/learnapidoc/docapis_finished_doc_result.html#sample-request" style="box-sizing: border-box; background-color: transparent; color: rgb(199, 37, 78); text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2><pre style="box-sizing: border-box; overflow: auto; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; display: block; padding: 20px; margin: 20px 0px; line-height: 1.42857; color: rgb(222, 222, 222); word-break: break-all; overflow-wrap: break-word; background-color: rgb(32, 32, 32); border: 1px solid rgb(204, 204, 204); border-radius: 4px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">curl -I -X GET "https://api.openweathermap.org/data/2.5/surfreport?zip=95050&amp;appid=APIKEY&amp;units=imperial&amp;days=2"
</pre><span style="color: rgb(51, 51, 51); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(232, 244, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;">(In the above code, replace `APIKEY` with your actual API key.)</span><h2 id="sample-response" style="box-sizing: border-box; font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-weight: 500; line-height: 1.1; color: rgb(68, 68, 68); margin-top: -8px; margin-bottom: 25px; font-size: 24px; padding-top: 20px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Sample response<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://idratherbewriting.com/learnapidoc/docapis_finished_doc_result.html#sample-response" style="box-sizing: border-box; background-color: transparent; color: rgb(199, 37, 78); text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2><p style="box-sizing: border-box; margin: 0px 0px 10px; font-size: 1.7rem; line-height: 2.6rem; color: rgb(51, 51, 51); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following is a sample response from the<span> </span><code style="box-sizing: border-box; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 15.3px; padding: 2px 4px; color: rgb(199, 37, 78); background-color: rgb(249, 242, 244); border-radius: 4px;">surfreport/{beachId}</code><span> </span>endpoint:</p><!--EndFragment-->
</body>
</html>



