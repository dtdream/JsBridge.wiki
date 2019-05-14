# Getting Started
You can find additional code examples in the /example folder

## Android side
create customWebViewClient which extends from `BridgeWebViewClient`

- call a interface that is registered on the Web side
  ```java
  customWebViewClient.callHandler(webView, JS_MENU_INTERFACE, new JSONObject().put("selectedId", item.getItemId()).toString(), null);
  ```
- register a interface
  ```java
  customWebViewClient.registerHandler(ANDROID_INTERFACE, new BridgeHandler() {
            @Override
            public void handler(String s, CallBackFunction callBackFunction) {
                //...
            }
        });
  ```

## Web side
- register a interface:
  ```javascript
  WebViewJavascriptBridge.registerHandler("jsMenuCallback", function(data, responseCallback) {
    _log("jsMenuCallback", data)
    var event = new CustomEvent('appMenuSelected', { detail: JSON.parse(data) });
    document.dispatchEvent(event);
  })
  ```
- call a interface that is registered on the Android side
  ```javascript
  WebViewJavascriptBridge.callHandler("CallApp", {
    apiName: apiName,
    params: params
  }, function(result) {
      success(result)
    }
  )
  ```

