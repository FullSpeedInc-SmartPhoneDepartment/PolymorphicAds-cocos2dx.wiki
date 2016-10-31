#### PolymorphicAds Cocos2dx SDKの追加

##### 以下のファイルをダウンロードします

* [CCFSAdNetwork](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-cocos2dx)
* [FSAdNetwork.framework](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-ios/tree/master/FSAdNetwork.framework)
* [FSAdNetwork-Resources.bundle](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-ios/tree/master/FSAdNetwork-Resources.bundle)

ダウンロードしたCCFSAdNetworkをCocos2dxプロジェクト内のClassesフォルダに追加する

---

##### 設定方法

追加するCocos2dxプロジェクトのxcodeプロジェクトを開き、
CCFSAdNetworkをClassesフォルダにドラッグ＆ドロップして追加、
frameworkをドラッグ＆ドロップして追加します。

###使用する標準フレームワーク

* CoreLocation.framework　 (位置情報取得）
* AdSupport.framework　(IDFA取得）
* CoreTelephony.framework (キャリア情報取得）
* SystemConfiguration.framework
* MediaPlayer.framework
* GameController.framework
* EventKit.framework
* MessageUI.framework
* Social.framework
* Accounts.framework

####フレームワーク使用時の設定

* Build Settings - Linking - Other Linker Flagsに設定
```objective-c
-all_load
-ObjC
```

####位置情報使用設定
```objective-c
	<key>NSLocationWhenInUseUsageDescription</key>
	<string>このアプリは位置情報を利用します。宜しいですか？</string>
```

#### RootViewControllerに下記を設定

```objective-c
-(void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:animated];
    cocos2d::Director::getInstance()->resume();
    cocos2d::Director::getInstance()->startAnimation();
}

- (void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];
    cocos2d::Director::getInstance()->pause();
    cocos2d::Director::getInstance()->stopAnimation();
}
```

###メインウィンドウ設定

PolymorphicAds iOS SDKバージョン1.2.0より、アプリのメインウィンドウをあらかじめSDKにセットしておくオプションが追加されました。
ウィンドウ(UIWindow)の重ね合わせを行っているアプリにおいて、特に動画再生後などにエンドカードの表示や呼び出し元ビューでのdelegateのキャッチがうまくいかないとき、あらかじめこちらのメソッドに呼び出し元のウィンドウオブジェクトをセットおくと解決する場合があります。

```objective-c
    // AppDelegate.mmのdidFinishLaunchingWithOptionsに追記
    [FSAdOption setMainKeyWindow:window];
```