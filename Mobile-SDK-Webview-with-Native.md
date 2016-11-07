

Amazon PaymentsモバイルSDKをWebViewで使う為には。

## 参考ページ
[Building Web Apps in WebView](https://developer.android.com/guide/webapps/webview.html)

## 全体的なフロー

![flow.png](flow.png)

Applicationでは、下記のMethodがWebViewから呼べるようにする必要があります。

[Application]
1. AuthorizationManager.authorize

  ログイン処理

2. PayWithAmazon.createOrderReference

  OrderReferenceIDの生成

  OrderReferenceIDが生成されたら、Backend serverからGetOrderReferenceDetailsの結果を取得する。

  成功か失敗かをWebViewに伝える

3. PayWithAmazon.changeShippingAddress

  住所変更フローの呼び出し

4. PayWithAmazon.changePaymentMethod

  支払い変更フローの呼び出し

5. PayWithAmazon.processPayment

  決済を実行

[WebView]
1. ログインボタンの設置

  クリックされたら、ApplicationのAuthorizationManager.authorizeを呼び出す。

2. OrderReferenceIDの作成

   注文タイミングで、ApplicationのPayWithAmazon.createOrderReferenceを呼び出します。

3. 住所変更

  ボタンを画面上に設置しクリックされたら、ApplicationのPayWithAmazon.changeShippingAddressを呼び出します。

4. 支払い方法の変更

    ボタンを画面上に設置しクリックされたら、ApplicationのPayWithAmazon.changePaymentMethodを呼び出します。

[Backend server]
1. GetOrderReferenceDetailsの結果を返すAPI

2. パラメータを署名する処理

  processPaymentでは、パラメータを署名する必要があります。
  そのパラメータをBackend serverに渡し、署名を返さないといけません。

#### Application 側で呼び出されるクラスを生成
```java
public class AmazonPay {
    Context mContext;

    /** Instantiate the interface and set the context */
    AmazonPay(Context c) {
        mContext = c;
    }

    /** Show a toast from the web page */
    @JavascriptInterface
    public void authorize() {
      AuthorizationManager.authorize(new AuthorizeRequest.Builder(requestContext)
      .addScope(ProfileScope.profile())
      .addScopes(PaymentScope.initiate(),
      PaymentScope.shippingAddress(),
      PaymentScope.instrument()).build());
    }
}
```

### WebViewから呼び出せるようにJavaScrip用にInterfaceを追加します。
```java
WebView webView = (WebView) findViewById(R.id.webview);
webView.addJavascriptInterface(new AmazonPay(this), "AmazonPay");
```


### WebViewのjavaScriptからNativeのMethodを呼び出す
```javascript

<script type="text/javascript">
  //ログインボタンがクリックされたら authorize を呼び出す
  document.getElementById("loginButton").addEventListener("click", function(){
      authorize();
  });

  function authorize(toast) {
    if (typeof(AmazonPay) != "undefined") {
      //AmazonPayは、Applicationから追加したObjectなので、WebViewから呼び出せるようになります。
      AmazonPay.authorize();
    } else {
      //AmazonPayが存在しないから、通常のブラウザからのアクセスかもしれない。
    }
  }
</script>
```
