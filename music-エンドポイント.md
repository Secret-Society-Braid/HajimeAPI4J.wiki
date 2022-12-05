# 概要

ふじわらはじめAPIの /music エンドポイントの情報を取得、リクエストするクラスになります。

## コード例

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/music?id=3525`

```java
import hajimeapi4j.api.endpoint.MusicEndPoint;  
import hajimeapi4j.internal.builder.MusicEndPointBuilder;  
import java.util.concurrent.CompletableFuture;  
  
class Scratch {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    MusicEndPointBuilder builder = MusicEndPointBuilder.createWith(3525);  
    
    // 同期的にリクエストを送信  
    MusicEndPoint responseSync = builder.build().complete();  
    
    // 取得した情報を出力  
    System.out.println(responseSync);  
    
    // 非同期的にリクエストを送信  
    CompletableFuture<MusicEndPoint> responseAsync = builder.build().submit();  
    
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/music?id=2907&hide=cd-member,live-member`

```java
import hajimeapi4j.api.endpoint.MusicEndPoint;  
import hajimeapi4j.internal.builder.MusicEndPointBuilder;  
import hajimeapi4j.util.enums.MusicParameter.Hide;  
import java.util.concurrent.CompletableFuture;  
  
class Scratch {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    MusicEndPointBuilder builder = MusicEndPointBuilder.createWith(2907);  
    
    // パラメータを設定  
    builder.setHide(Hide.CD_MEMBER, Hide.LIVE_MEMBER); // CDメンバーとライブメンバーを非表示にする  
    
    // 同期的にリクエストを送信  
    MusicEndPoint responseSync = builder.build().complete();  
    
    // 取得した情報を出力  
    System.out.println(responseSync);  
    
    // 非同期的にリクエストを送信  
    CompletableFuture<MusicEndPoint> responseAsync = builder.build().submit();  
    
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

## リクエストの送信

ビルダークラスのインスタンス作成時に、`id` を指定してインスタンスを作成できるようになっています。

### 必須パラメータについて

`id` が必須指定となっています。

`MusicEndPointBuilder`ではインスタンスの作成時に必ず指定して作成するような仕組みとしています。

#### id パラメータ

**設定方法**

```java
MusicEndPointBuilder builder = MusicEndPointBuilder.createWith(/* 自然数 */)
```

楽曲DB様の方で割り振られているIDを指定してインスタンスを作成します。

ID直接指定の際は、`/list`エンドポイントにて取得できる情報から`fromAPI()`を呼び出すことで同じインスタンスを作成することができるため、そちらの利用も推奨です。

### 各種任意パラメータについて

ビルダークラスのインスタンスから`setter`を使用することで指定することができます。

#### hide パラメータ

**設定方法**

```java
builder.setHide(/* MusicParameter.Hide内の列挙 */)
```

出力を省くデータを指定し、高速化を図ります。

設定できる値と列挙との対応は以下の通りです。

|値|列挙での対応|
|:--:|:--:|
|cd-member|MusicParameter.Hide.CD_MEMBER|
|live-member|MusicParameer.Hide.LIVE_MEMBER|
