### PolymorphicAds Cocos2dx SDKについて

##### 対応環境について
<pre>
Cocos2d-x v3以上
それ以下のバージョンに関しては動作保証対象外となります。
</pre>

##### 前提

iOS、Androidの環境設定については、下記をご参照ください。

* [PolymorphicAds iOS SDKについて](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-ios/wiki/PolymorphicAds-iOS-SDK%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
* [PolymorphicAds Android SDKについて](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/PolymorphicAds-Android-SDK%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

##### 事前準備
<pre>
●広告枠の設定
管理画面からメディア登録/広告枠の作成を行い、"ユニットid"を取得ください。
(https://www.polymorphicads.jp/media/login)
　※メディアのご登録には弊社にて登録審査を実施させて頂きます。
　　(3営業日以内に審査が完了しない場合は、大変お手数ですがお問い合わせください。）
</pre>
<pre>
●PolymorphicAds SDKの取得
管理画面の"SDKダウンロード"からSDKをダウンロードしてください。
　※審査待ちの状態でも、SDKダウンロード、ユニットidの取得ができます。
</pre>

##### ご注意

* ７日間インプレッションが発生しなかった広告ユニットは自動的に配信停止になります。お客様には配信停止の１日前と配信停止時にメールにてお知らせしています。配信を再開するときは管理画面からステータスを更新することで再開できます。（配信停止までの期間は変更されることがありますのでご承知ください）

***